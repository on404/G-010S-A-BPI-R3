# Nokia G-010S-A GPON stick on a Banana Pi BPI-R3

Flashing firmware, enabling 2.5 Gbit/s and replacing the ISP's GPON module, using only a BPI-R3 running OpenWrt 25.x. No PC SFP card, media converter or serial adapter was needed.

These are the exact steps that worked on one real setup (Bezeq fiber in Israel, stick bought on AliExpress), including the problems that came up on the way. Personal identifiers are replaced with placeholders (see [Placeholders](#placeholders)).

- [docs/brief.md](docs/brief.md): short summary and the problem/cause/fix table
- [docs/session-log.md](docs/session-log.md): every step in order, with commands and results
- [firmware/](firmware/README.md): the stick's original firmware `3FE46398CGCB82` (CGC.B82p01, 2021-03-04), not in other archives
- [docs/hardening.md](docs/hardening.md): what the stock stick exposes (telnet with no login, web, debug agent), threat model, and the hardened custom firmware
- [docs/custom-firmware.md](docs/custom-firmware.md): every command to build, flash and switch the custom firmware, and every issue on the way

## Status (19 Dec 2026)

The G-010S-A ran on the fiber with stock BGCB22 (16 Dec), then with a hardened custom firmware (19 Dec). After that test, Bezeq's own stick was put back in SFP1 by owner choice; the G-010S-A is the hardened spare. See [docs/hardening.md](docs/hardening.md).

## Result

| Item | Value |
| --- | --- |
| ISP | Bezeq (Israel), fiber (GPON) |
| Stick | Nokia G-010S-A, EEPROM part `3FE46541AA`, bought on AliExpress |
| Firmware | `3FE46398BGCB22` in image1 (stock, kept as the way back); hardened custom image built from BGCB22 in image0 ([docs/custom-firmware.md](docs/custom-firmware.md)) |
| Link speed | 2.5 Gbit/s, auto-select (`sgmii_mode 5`) |
| GPON serial | Copied from Bezeq's module (Nokia `3FE49476AB`) |
| Router port | SFP1, network device `br-wan` |
| SLID | Not needed: Bezeq registered the stick with the serial alone (state O5) |

## Placeholders

Placeholders used across this guide and [docs/session-log.md](docs/session-log.md):

| Placeholder | Meaning |
| --- | --- |
| `<ROUTER_IP>` | Your BPI-R3's LAN address |
| `<STICK_MAC>` | The stick's MAC address (found in Step 2) |
| `<STICK_LL>` | The stick's IPv6 link-local address, `fe80::...` (found in Step 2) |
| `<VENDOR>` | First 4 characters of a GPON serial, e.g. `ALCL` |
| `<ISP_SERIAL_HEX>` | Last 8 hex characters of the ISP module's GPON serial |
| `<STICK_SERIAL_HEX>` | Last 8 hex characters of the stick's original serial |

Never type the `<` or `>`: the shell reads them as file redirection.

## Before you start

All commands run in an SSH session on the router (`ssh root@<ROUTER_IP>`) unless a step says to run them on the stick.

- **Router:** BPI-R3 on OpenWrt 25.x. Packages are installed with `apk`, not `opkg`.
- **Stick:** in the **SFP2** cage for setup. SFP1 keeps the ISP module, so the internet stays up until Step 9.

**Warnings**

- Never write to the firmware slot that is running.
- Do not unplug the stick or power off the router while `mtd write` runs.
- Keep the full backup from Step 4. Partition `ri` (mtd8) holds the stick's original identity.
- Never connect two devices with the same GPON serial to the fiber at the same time.
- Use only the serial of your own ISP-provided ONT.

## Step 1: Bring up the SFP2 link

The Linux kernel has an SFP quirk for part `3FE46541AA` that adds 2500base-X, so the port comes up at 2.5 Gbit/s. A stick on factory settings runs at 1 Gbit/s, so the link stays down (`NO-CARRIER`). The fix is to advertise 1000base-X only and then turn off auto-negotiation.

```sh
dmesg | grep -i sfp        # expect: sfp sfp-2: module ALCATELLUCENT 3FE46541AA ...
ethtool -s sfp2 advertise 0x20000000000
sleep 10
ethtool -s sfp2 autoneg off
ethtool sfp2 | grep -E "Speed|Link detected|Auto-negotiation"
```

Expected: `Speed: 1000Mb/s`, `Auto-negotiation: off`, `Link detected: yes`.

- Advertising 1 Gbit/s alone gives `Link detected: yes`, but almost no data passes. `autoneg off` is what lets data through.
- These settings are lost when the stick is reinserted or the router reboots. Run the commands again after either.
- After Step 7 they are no longer needed.

## Step 2: Find the stick

This unit did not answer at `192.168.1.10`, the address in the community docs. Find it by its MAC and reach it over its IPv6 link-local address, which works whatever IPv4 address it has.

```sh
apk update
apk add ip-full ip-bridge
bridge fdb show dev sfp2                 # the entry without "permanent" is <STICK_MAC>
ping -6 -c 4 ff02::1%br-lan
ip neigh show | grep -i <STICK_MAC>      # gives <STICK_LL>
```

To be sure it is the stick: `ping -6 -c 3 <STICK_LL>%br-lan`, pull the stick out, ping again. The replies must stop.

## Step 3: Log in over SSH

The stick runs dropbear 2016.74. OpenSSH 10.6 only connected with one exact set of old algorithms; other sets ended in `Connection reset` during key exchange. OpenWrt's built-in dropbear client cannot use these settings, so install OpenSSH:

```sh
apk add openssh-client
mkdir -p /root/.ssh
cat > /root/.ssh/config <<'EOF'
Host sfp
    HostName <STICK_LL>%%br-lan
    User ONTUSER
    KexAlgorithms diffie-hellman-group1-sha1
    HostKeyAlgorithms ssh-rsa
    Ciphers aes128-cbc
    MACs hmac-sha1
EOF
ssh sfp          # password: SUGAR2A041 (factory default)
```

- In `~/.ssh/config` a `%` must be written as `%%`.
- One-line commands (`ssh sfp "command"`) run without the stick's full PATH. Prefix them with `PATH=/opt/lantiq/bin:/usr/sbin:/sbin:/usr/bin:/bin` (this covers both the system tools and `onu`, which is in `/opt/lantiq/bin`), or log in interactively.
- The web page ("GPON Home Gateway", login `adminadmin` / `ALC#FGU`) only offers Password, SLID Configuration and Factory Default: no firmware upgrade, no SSH switch.

## Step 4: Back up all partitions

Each `ssh sfp` command below asks for the SSH password (`SUGAR2A041`), so expect 12 prompts in total:

```sh
mkdir -p /tmp/sfp-backup
for n in 0 1 2 3 4 5 6 7 8 9 10; do ssh sfp "cat /dev/mtd$n" > /tmp/sfp-backup/mtd$n.bin; done
ssh sfp "PATH=/usr/sbin:/sbin:/usr/bin:/bin fw_printenv" > /tmp/sfp-backup/fw_printenv.txt
ls -l /tmp/sfp-backup
```

| File | Partition | Bytes |
| --- | --- | --- |
| mtd0.bin | uboot | 262144 |
| mtd1.bin | uboot_env | 524288 |
| mtd2.bin | linux (image0) | 6291456 |
| mtd3.bin | rootfs | 5078680 |
| mtd4.bin | rootfs_data | 65536 |
| mtd5.bin | image1 | 6291456 |
| mtd6.bin | configfs | 1048576 |
| mtd7.bin | logfs | 2162688 |
| mtd8.bin | ri (identity) | 65536 |
| mtd9.bin | sfp | 65536 |
| mtd10.bin | ribackup | 65536 |

The router's `/tmp` is erased at reboot. Copy the folder off the router (from a PC): `scp -O -r root@<ROUTER_IP>:/tmp/sfp-backup .`

Do not publish these files: they contain the stick's serial and MAC.

## Step 5: Download and copy the firmware

Use `curl -L` and the raw link. The `/blob/` page link saves a ~167 KB web page instead of the firmware, and the `/raw/` link without `-L` saves 0 bytes.

```sh
mkdir -p /tmp/sfp-firmware && cd /tmp/sfp-firmware
curl -L -o 3FE46398BGCB22.bin "https://raw.githubusercontent.com/hwti/G-010S-A/main/firmwares/3FE46398BGCB22.bin"
ls -l 3FE46398BGCB22.bin     # must be 6291456
md5sum 3FE46398BGCB22.bin    # must be 40b5b3755e6b6c90ccec2cdd9cf721d7

ssh sfp "df -h /tmp"
cat /tmp/sfp-firmware/3FE46398BGCB22.bin | ssh sfp "cat > /tmp/image.bin"
ssh sfp "md5sum /tmp/image.bin"   # must match again
```

## Step 6: Flash image1

Before: image0 ran `3FE46398CGCB82`, image1 held `3FE46398BFIB36`. Writing to image1 keeps CGCB82 as the fallback. A copy of CGCB82 is in [firmware/](firmware/README.md).

On the stick (`ssh sfp`):

```sh
upgradestatus                      # continue only if "current running image is image0"
mtd write /tmp/image.bin image1    # wait for the prompt
update_env_flag 1
reboot
```

After 2 minutes, on the router:

```sh
ping -6 -c 3 <STICK_LL>%br-lan
ssh sfp "PATH=/usr/sbin:/sbin:/usr/bin:/bin upgradestatus"
```

Expected:

```
current running image is  image1 !
next_active=1
commit=1
boot_fail=0
image0_version=3FE46398CGCB82
image1_version=3FE46398BGCB22
```

## Step 7: Enable 2.5 Gbit/s

With `sgmii_mode 5` the stick picks 1 or 2.5 Gbit/s by itself, so the router's default 2.5 Gbit/s works and Step 1 is no longer needed.

```sh
# on the stick
fw_setenv sgmii_mode 5
reboot
```

Reinsert the stick, then on the router:

```sh
ethtool sfp2 | grep -E "Speed|Link detected"   # Speed: 2500Mb/s, Link detected: yes
ping -6 -c 3 <STICK_LL>%br-lan
```

## Step 8: Copy the ISP serial onto the stick

Read the ISP module's serial. This only reads its EEPROM:

```sh
dmesg | grep -i "sfp-1"     # ... module NOKIA 3FE49476AB ... sn <VENDOR><ISP_SERIAL_HEX>
ethtool -m sfp1
```

On this module the serial is also stored in GPON form at EEPROM offset `0x1E8`: 4 ASCII vendor bytes followed by 4 serial bytes.

On the stick:

```sh
ritool set OperatorID 0000
ritool set MfrID <VENDOR>
ritool set G984Serial <ISP_SERIAL_HEX>
ritool set YPSerialNum <ISP_SERIAL_HEX>
reboot
```

Check with `onu gtcsng`. It prints the serial as 8 decimal numbers: the 4 vendor letters as ASCII codes (`ALCL` = `65 76 67 76`), then the 4 serial bytes.

## Step 9: Move the stick to SFP1 and test

The internet is off for a few minutes during this step.

```sh
uci get network.wan.device     # here: br-wan
```

Swap: unplug the fiber, take the ISP module out of SFP1, put the stick in SFP1, plug the fiber into the stick. After 2-3 minutes:

```sh
ethtool sfp1 | grep -E "Speed|Link detected"
ssh -oKexAlgorithms=diffie-hellman-group1-sha1 -oHostKeyAlgorithms=ssh-rsa \
    -oCiphers=aes128-cbc -oMACs=hmac-sha1 ONTUSER@<STICK_LL>%br-wan
# on the stick:
onu ploamsg
```

| curr_state | Meaning |
| --- | --- |
| 5, stable | Registered with the ISP |
| 2-4, or changing | ISP probably needs a SLID or another ID |
| 1 | No light: check the fiber connector |

Result here: `curr_state=5`. Then on the router:

```sh
ifstatus wan | grep -A2 '"ipv4-address"'
ping -c 4 1.1.1.1
ping -c 4 google.com
```

All worked with the existing WAN settings: no SLID, VLAN or other change was needed.

**Before relying on the stick, read the next step.** The stock firmware listens on telnet (no login), web and a debug port.

**Rule for every stick swap:** power-cycle the router (10 s off), wait 5 minutes, then check. The router keeps the previous stick's port mode, and the DNS chain can get stuck after many WAN drops.

**A legitimate alternative to copying the serial:** ask Bezeq to activate the stick with its own serial. Activation is done through customer service or a technician and needs an approved device's serial; Bezeq approves the G-010S-A only with firmware `3FE47111AGAA92` or `3FE46398BGCB22` ([ftth-il](https://github.com/yuvadm/ftth-il/)).

## Step 10: Harden the stick

The stock G-010S-A listens on four ports: SSH 22 (public default password), telnet 23 (`telnetd -l /bin/ash`, no login at all), web 80 (public default login) and a GPON debug agent on 9000. Bezeq's own stick answers only ping.

Changes made on the running stick are lost at every reboot: `/` is a read-only squashfs and `/etc` is a RAM disk rebuilt at boot. The fix is a custom image: BGCB22 with the three services removed (boot links and programs), an own password and fixed SSH host keys, written to the spare slot.

- Why, threat model, lock-out risk and checks: [docs/hardening.md](docs/hardening.md)
- Every command: [docs/custom-firmware.md](docs/custom-firmware.md)

**Warning:** after the new image boots, Nokia's `first_boot.sh` commits it. A wrong password then locks you out, because going back needs a login. Enable the serial console first (see hardening.md, section 7). The custom image is not covered by Bezeq's approval.

## Rollback and troubleshooting

**Fastest rollback:** put the ISP module back in SFP1. It is never changed.

| Problem | Fix |
| --- | --- |
| `NO-CARRIER` on sfp2 | Step 1: advertise `0x20000000000`, wait 10 s, `autoneg off` |
| `selection of interface failed` in dmesg | A wrong `ethtool` value left no valid mode. Reinsert the stick, redo Step 1 |
| Link up but no MAC in `bridge fdb` | `autoneg off` is missing |
| No answer at 192.168.1.10 | Use the IPv6 link-local address (Step 2) |
| `ssh`: `Connection reset` | Use exactly the algorithm set in Step 3 |
| `ssh`: `Bad key types ... ssh-dss` | OpenSSH 10 removed ssh-dss; drop it |
| `percent_expand: unknown key %b` | Write `%%br-lan` in `~/.ssh/config` |
| `Could not resolve hostname sfp` | The Step 3 config file does not exist |
| `fw_printenv` or `onu`: not found | Add the PATH, or log in interactively |
| `-ash: can't open wan` | A `<placeholder>` was typed literally |
| Wrong firmware MD5 | Use `curl -L` with the raw.githubusercontent.com link |
| Stick changes (password, services) gone after reboot | By design: `/etc` is in RAM. Use the custom firmware (Step 10) |
| Bezeq's stick back in SFP1: `Link detected: no` | Router kept the 2.5 Gbit/s port mode: power-cycle the router, wait 5 min |
| WAN up but names don't resolve (`curl` `rc=6`) | DNS chain stuck after many WAN drops: power-cycle the router |

- **Old firmware back:** on the stick, `update_env_flag 0`, then `reboot`.
- **Stick's own identity back:** set `MfrID` and `G984Serial` to the original values (Step 8 commands), or restore from `mtd8.bin`.

## Sources

- [hwti/G-010S-A](https://github.com/hwti/G-010S-A): firmware files, logins, upgrade commands, `sgmii_mode`, serial commands
- [hack-gpon: Nokia G-010S-A](https://hack-gpon.github.io/ont-nokia-g-010s-a/): `ritool set OperatorID 0000`, status commands
- [Linux: net: sfp: add some quirks for GPON modules](https://lkml.iu.edu/hypermail/linux/kernel/2007.2/05495.html): the `3FE46541AA` 2500base-X quirk
- [yuvadm/ftth-il](https://github.com/yuvadm/ftth-il/): Bezeq GPON details, approved ONTs and firmware
- [hack-gpon mirror: Nokia G-010S-A](https://hack-gpon.pages.dev/ont-nokia-g-010s-a): flash layout, modifying firmware, serial console
- [OpenWrt wiki: BananaPi BPI-R3](https://openwrt.org/toh/sinovoip/bananapi_bpi-r3): SFP2 in br-lan, SFP1 in br-wan

Use at your own risk. The firmware in [firmware/](firmware/README.md) is Nokia's software; see the notice there.
