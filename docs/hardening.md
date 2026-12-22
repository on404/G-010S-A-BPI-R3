# Hardening the G-010S-A: security review and custom firmware

What the stock G-010S-A exposes, why hardening it on the running stick fails, and how a custom firmware fixed it for good. Every command is in [custom-firmware.md](custom-firmware.md). Personal identifiers are replaced with placeholders, listed in the [README](../README.md#placeholders).

## Status (19 Dec 2026)

| Item | State |
| --- | --- |
| G-010S-A | Custom firmware in image0: telnet, web server and DTI agent removed, own password, fixed SSH host keys. Tested in service on the fiber; now the hardened spare |
| Bezeq's stick (G-010S-Q) | Back in SFP1 by owner choice |
| Stock firmware on the A | Still in image1 (BGCB22), as the way back |
| Never | Both sticks on the fiber at the same time: they carry the same GPON serial |

## 1. The two sticks

| Item | G-010S-Q (Bezeq's module) | G-010S-A (own, stock firmware) |
| --- | --- | --- |
| Part / chip | NOKIA `3FE49476AB`, Realtek RTL9601CI | ALCATELLUCENT `3FE46541AA`, Lantiq PEB98035 |
| Firmware | Bezeq's, maintained by the ISP | Community (BGCB22), no updates |
| Link to router | 1 Gbit/s (1000base-X) | 2.5 Gbit/s (`sgmii_mode 5`) |
| Speed on a 1000/100 plan | About 940 Mbit/s (PPPoE ceiling) | The same: 2.5 Gbit/s adds nothing on this plan |
| Address | `192.168.100.1` | No IPv4; IPv6 link-local `<STICK_LL>` only |
| Services | None: answers ping only (22, 23, 80, 443, 8080 closed) | SSH 22, telnet 23, web 80, DTI debug agent 9000 |
| Logins | None | Public defaults: SSH `ONTUSER` / `SUGAR2A041`, web `adminadmin` / `ALC#FGU` |
| Keeps changes after reboot | n/a | No: `/etc` is a RAM disk (section 3) |
| Monitoring on the router | Works (temperature, RX power via hwmon) | Not checked yet |
| Heat | 76-80 °C with a clip-on heatsink | Not measured |

## 2. Issues found and how each was handled

Found with `netstat -tln`, `ls /etc/init.d/` and `cat /etc/passwd` on the stick.

| # | Issue | Risk | Fix | Status |
| --- | --- | --- | --- | --- |
| 1 | Telnet with no login: `telnetd -l /bin/ash` on port 23 | Anyone who reaches the stick gets a shell without a password | Boot link `S50telnet` and the `telnetd` program removed from the image | Fixed |
| 2 | Web server `/webs/thttpd` on port 80 | Admin page with a public default login | `S50thttpd.sh` and `thttpd` removed | Fixed |
| 3 | GPON chip debug agent `gpon_dti_agent` on port 9000 | Low-level debug access, typically no login | `S87load_dti_agent.sh` and `gpon_dti_agent` removed; the internet works without it | Fixed |
| 4 | Default SSH password `SUGAR2A041` | Public, same on every unit | Own password (MD5-crypt) built into the image's `/etc/shadow` | Fixed |
| 5 | New SSH host key at every boot | A fake stick looks the same as a normal key change | Fixed RSA/DSS host keys built into the image | Fixed |
| 6 | dropbear 2016.74, needs `diffie-hellman-group1-sha1`, `ssh-rsa`, `aes128-cbc`, `hmac-sha1` | Weak crypto | Can't be upgraded inside Nokia's firmware. Contained: port 22 is the only service, reachable from the router only; old algorithms allowed only for `Host sfp` | Accepted |
| 7 | Copied GPON serial | Two devices with one identity disrupt the line | Only one stick on the fiber. To use the A elsewhere, restore its own serial (`<STICK_SERIAL_HEX>`, kept in `mtd8.bin`) | By procedure |
| 8 | Old firmware, no updates | Unknown bugs stay | Contained like #6 | Accepted |

## 3. Why the stick forgets every change

```sh
mount | grep -vE 'proc|sysfs|devpts|debugfs'   # / = squashfs (ro), /etc = tmpfs 32 MB, /configs + /logs = jffs2
df -h                                          # tmpfs 32.0M ... /etc
cat /proc/mtd                                  # rootfs_data: 64 KB, not mounted
```

- `/` is a read-only squashfs. There is no overlay.
- `/etc` is a 32 MB RAM disk that Nokia's firmware fills from the read-only system at every boot. Password, service links and SSH host keys are rebuilt each time.
- What survives a reboot: U-Boot variables (`fw_setenv`), the identity partition (`ritool`) and `configfs`.

Test on 16 Dec: telnet, web and DTI agent stopped, their boot links removed, password changed. After the stick's reboot all of it was back.

## 4. Options considered

| Option | What it takes | Result |
| --- | --- | --- |
| 1. Use Bezeq's stick | Swap back | No services, but a closed box again |
| 2. Router-side lockdown (`ont-lock.sh`) | `sshpass`, a cron job every 5 min that logs in and kills the services | Worked, but up to 5 min open after each stick boot, default password stored on the router, host key check off. Used as an interim fix, removed 19 Dec |
| 3. Boot hook in `configfs` | A script the firmware runs from a writable area | None exists: nothing runs from `/configs` or `/logs` |
| **4. Custom firmware (chosen)** | Unpack BGCB22's squashfs, remove the services, set password and keys, repack, write to the spare slot | Permanent hardening |
| 5. Accept the risk | Document it | No work, no protection |

## 5. Defense in layers

1. **Firmware (issues 1-5).** What was removed from the image can't come back at reboot.
2. **Network (issues 6, 8).** The stick has no IPv4 address, only an IPv6 link-local address on `br-wan`. LAN devices can't reach link-local addresses on another segment, and the router blocks IPv6 forwarding from the LAN. Only the router reaches port 22.
3. **Procedure (issue 7).** One stick on the fiber; the other stored off it.

## 6. Threat model

| Attacker | How they reach the stick | What they gain | What stops them |
| --- | --- | --- | --- |
| Infected device on the home LAN | Only while the stick sits in SFP2 (`br-lan`), during setup | Shell without a password over telnet (stock firmware) | In SFP1 the stick is on `br-wan`, out of the LAN's link-local reach |
| Whoever controls the router | Directly, over `br-wan` | Control of the stick | Own password and fixed key. If the router is compromised, the stick is no longer the main problem |
| Physical access to the stick | Pull it from the cage | The GPON serial, i.e. the line identity | Physical security; one stick on the fiber |
| The ISP | OMCI over the fiber | Remote configuration of the stick | Not under our control; same as with Bezeq's own stick |
| Firmware source | A tampered file in an archive | Their code on the stick | MD5 catches corruption, not malice: trust in the source |

The riskiest moment of the whole project was setup: the stock stick in SFP2, on the same bridge as every home device, with telnet open and no password.

## 7. If you lock yourself out

U-Boot's `select_image` boots `next_active` once when it differs from `commit`. But Nokia's `startup.sh` runs `first_boot.sh` as soon as Linux comes up, and it commits the new slot. So:

- A boot that fails **before Linux** still falls back to the old slot.
- A boot that works **but with a wrong password** is permanent. Going back (`fw_setenv commit 1; fw_setenv next_active 1; reboot`) needs a login.

To reduce the risk:

1. Check the password before repacking (`openssl passwd -1` asks twice) and save it in a password manager first.
2. Work with the stick in SFP2, without fiber, so the internet stays up on the other stick.
3. Prepare a way in that doesn't depend on SSH: the stick has a serial console on the SFP pins (115200, 8-N-1), enabled with `fw_setenv bootdelay 5`, `fw_setenv asc0 0`, `fw_setenv preboot` ([hack-gpon](https://hack-gpon.github.io/ont-nokia-g-010s-a/)). U-Boot variables survive reboot, so this must be done **before** the switch. Not done in this project.

## 8. Remaining risks

| Risk | Handling |
| --- | --- |
| Old dropbear crypto (#6) | Router-only reach; legacy algorithms only for `Host sfp` in `/root/.ssh/config` |
| `/mnt/data/sfp-fw` on the router holds the image, the password hash and the stick's private SSH keys | `chmod 700` (root only). Copy to the PC encrypted, outside synced folders. **Never commit it** |
| Going back to stock firmware (image1) reopens issues 1-5 | Only for testing; Bezeq's stick is used for line support calls |
| Bezeq's approval covers BGCB22 **unmodified** | The custom firmware is not covered; keep Bezeq's stick for support |
| The A is not monitored yet | Before long-term use, check that `sfp=` and `rx=` values appear in the router's watchdog log |

## 9. Check that it's still hardened

On the router, `ssh sfp` (own password, no `CHANGED` warning). Then on the stick:

```sh
netstat -tln | grep LISTEN                       # only port 22 (two lines)
ps | grep -cE '[t]elnetd|[t]httpd|[g]pon_dti'    # 0
sed -n 3p /proc/mtd                              # mtd2 ... "linux" = running the custom image0
```

`SUGAR2A041` must be refused.

## 10. Swapping sticks

**Rule: after every stick swap, power-cycle the router (10 s off), wait 5 minutes, then check.** The router keeps the previous stick's port mode (2.5 Gbit/s for the A, 1 Gbit/s for the Q), and after many WAN drops the DNS chain can get stuck. Both cost three days on 16-19 Dec and were fixed by one power cycle.

```sh
ethtool sfp1 | grep -E 'Speed|Link detected'        # A: 2500Mb/s, Q: 1000Mb/s; yes
ifstatus wan | grep -m1 '"up"'                       # true (if not after 5 min: ifup wan)
nslookup on.quad9.net 127.0.0.1 | grep -A1 '^Name'   # DNS answers
ping -c 2 192.168.100.1 | tail -1                    # Q only: the stick answers
```

If the Q has no link and power-cycling doesn't help:

| What you see | Meaning | Next step |
| --- | --- | --- |
| No module line in `dmesg` | Q not detected | Reseat it until it clicks |
| `configuring for inband/2500base-x`, advertised only 2500baseX | Port still in the A's mode | `ethtool -s sfp1 advertise 0x20000000000`, wait 10 s; if no traffic, `ethtool -s sfp1 autoneg off` |
| `Link detected: yes`, WAN down | Router side fine | Wait 5 min, `ifup wan`, check the fiber connector |
