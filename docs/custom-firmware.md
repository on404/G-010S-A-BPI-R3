# G-010S-A custom firmware: every command and every issue

Every command used to build, flash and switch the hardened firmware (16-19 Dec 2026), and every problem met on the way. The why is in [hardening.md](hardening.md). Personal identifiers are replaced with placeholders, listed in the [README](../README.md#placeholders); `<IMAGE_MD5>` is the md5 of your own built image.

**Where commands run:** **router** = `root@bpi-r3`, **stick** = `ONTUSER@SFP` (reached from the router with `ssh sfp`).

> **Partition numbers change with the running slot.** The running image is always named `linux`. Running image0 (as in the [README](../README.md) backup): mtd2 = `linux` (image0), mtd5 = `image1`. Running image1 (as here): mtd2 = `image0`, mtd3 = `linux` (image1), mtd4 = `rootfs`. Always read `cat /proc/mtd` first. The write in step 11 checks the name and size before writing.

## Commands

### 1. Why the stick forgets changes (stick)

```sh
mount | grep -vE 'proc|sysfs|devpts|debugfs'   # / = squashfs (ro), /etc = tmpfs 32 MB, /configs + /logs = jffs2
cat /proc/mtd
df -h /configs                                 # 1 MB, writable
ls /configs /configs/etc
cat /usr/exe/cfglnk.sh                         # links /configs/etc/* into /etc only if the name is missing
ls -la /etc | grep -- '->'
cat /etc/rc.local                              # stock rc.local exists (empty)
grep -n 'rc.local' /etc/init.d/*               # run by S95done
```

Result: nothing on the stick runs anything persistent, so the fix must go into the firmware image.

### 2. Interim router lockdown (router), removed 19 Dec

```sh
cp /etc/crontabs/root /root/crontab.pre-ontlock
apk add sshpass
# /root/ont-lock.sh: ping the stick's link-local; ssh with the default password;
# killall telnetd thttpd gpon_dti_agent; logger "closed N port(s)"
echo '*/5 * * * * /root/ont-lock.sh' >> /etc/crontabs/root
/etc/init.d/cron restart
logread -e ont-lock | tail -2                  # ont-lock: closed 3 port(s) on the stick
```

### 3. Read the firmware layout (stick)

```sh
cat /proc/mtd                                  # mtd2 "image0" 6 MB, mtd3 "linux" 6 MB, mtd4 "rootfs"
fw_printenv | grep -E '^(commit|next_active|image0_is_valid|image1_is_valid|bootcmd)='
for n in 0 1 2 3 4 5; do printf "mtd$n: "; dd if=/dev/mtd$n bs=4 count=1 2>/dev/null | grep -q hsqs && echo squashfs || echo -; done
```

### 4. Shortcuts used from the router

```sh
export SSHPASS=SUGAR2A041
SFP="sshpass -e ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o ConnectTimeout=5 -o LogLevel=ERROR sfp"
P='export PATH=/usr/sbin:/sbin:/usr/bin:/bin:/opt/lantiq/bin:/usr/exe;'
```

`$SFP "$P <command>"` runs a command on the stick from the router. `$P` is needed because a non-interactive login has a short PATH. The host key check is off only because the stock stick makes a new key at every boot; this is removed in step 16.

### 5. Copy the stock firmware to the router (router)

```sh
mkdir -p /mnt/data/sfp-fw && cd /mnt/data/sfp-fw
$SFP 'cat /dev/mtd3' > image1-linux.bin        # whole slot: kernel + squashfs
$SFP 'cat /dev/mtd4' > image1-rootfs.sqfs      # the squashfs only
$SFP 'md5sum /dev/mtd3 /dev/mtd4'
md5sum image1-linux.bin image1-rootfs.sqfs     # must match the stick
apk add squashfs-tools-unsquashfs squashfs-tools-mksquashfs
unsquashfs -s image1-rootfs.sqfs               # xz, block 262144
```

### 6. Check the image structure (router)

```sh
hexdump -C -n 64 image1-linux.bin                                     # uImage: size 0x1280a0 (+64 header)
dd if=image1-linux.bin bs=1 skip=1212640 count=4 2>/dev/null; echo   # hsqs = squashfs starts at 0x1280e0
hexdump -C -s 96 -n 16 image1-rootfs.sqfs                             # Nokia's 12-byte xz options
unsquashfs -d root image1-rootfs.sqfs                                 # unpack into ./root
```

| Part | Bytes | Content |
| --- | --- | --- |
| uImage | 0 to 1212640 | U-Boot header + compressed kernel |
| squashfs | from 1212640 (`0x1280e0`) | Root file system, at most 5013280 bytes |
| Padding | to 6291456 | `0xFF` bytes |

### 7. Read the boot logic (router to stick)

```sh
$SFP "$P fw_printenv" | grep -iE 'boot|image|commit|active|fail|valid'
```

`select_image`: if `next_active` differs from `commit`, U-Boot boots `next_active` once. Nokia's `first_boot.sh` then commits it (issue 10).

### 8. Inspect the unpacked system (router)

```sh
cd /mnt/data/sfp-fw/root
ls etc/rc.d | grep -E 'telnet|thttpd|dti|dropbear'
sed -E 's/^([^:]*):(\$[0-9a-z]+\$|[^:]{0,2}).*/\1 hash-type=\2/' etc/shadow    # $1$ = MD5-crypt
ls -la etc/dropbear                                        # empty key files: new keys every boot
grep -nE 'keygen|host_key' etc/init.d/dropbear
find . -path ./dev -prune -o \( -name rc.d -o -name 'S50telnet' -o -name '*.tar*' \) -print   # only etc/ feeds /etc
```

### 9. Make the changes (router)

```sh
cd /mnt/data/sfp-fw/root
rm etc/rc.d/S50telnet etc/rc.d/S50thttpd.sh etc/rc.d/S87load_dti_agent.sh
H=$(openssl passwd -1) && sed -i "s|^ONTUSER:[^:]*:|ONTUSER:$H:|" etc/shadow      # own password
$SFP 'cat /etc/dropbear/dropbear_rsa_host_key' > etc/dropbear/dropbear_rsa_host_key
$SFP 'cat /etc/dropbear/dropbear_dss_host_key' > etc/dropbear/dropbear_dss_host_key
chmod 600 etc/dropbear/*; unset H
```

Save the password in a password manager before going on (see [hardening.md, section 7](hardening.md#7-if-you-lock-yourself-out)).

To make room (issue 9), remove the programs themselves too:

```sh
cd /mnt/data/sfp-fw
find root -path root/dev -prune -o \( -name thttpd -o -name gpon_dti_agent -o -name telnetd \) -print > rm.list
xargs rm -f < rm.list
```

### 10. Repack and build the image (router)

```sh
cd /mnt/data/sfp-fw
mksquashfs root new-rootfs.sqfs -comp xz -b 262144 -noappend -no-xattrs
S=$(wc -c < new-rootfs.sqfs); echo "size $S (limit 5013280)"
head -c 1212640 image1-linux.bin > new-image0.bin                        # kernel part
cat new-rootfs.sqfs >> new-image0.bin                                     # new system
tr '\000' '\377' < /dev/zero | head -c $((6291456 - 1212640 - S)) >> new-image0.bin   # pad to 6 MB
ls -l new-image0.bin                                                      # 6291456
dd if=new-image0.bin bs=1 skip=1212640 count=4 2>/dev/null; echo          # hsqs
unsquashfs -l new-rootfs.sqfs | grep -cE 'S50telnet|S50thttpd|S87load_dti|thttpd$|gpon_dti_agent$|telnetd$'   # 0
md5sum new-image0.bin                                                     # <IMAGE_MD5>
```

### 11. Write the image to the spare slot (router to stick)

```sh
$SFP 'cat > /tmp/new-image0.bin' < new-image0.bin
$SFP 'md5sum /tmp/new-image0.bin'                                         # <IMAGE_MD5>
$SFP "$P"'grep -q "^mtd2: 00600000 00010000 \"image0\"" /proc/mtd && mtd write /tmp/new-image0.bin image0 && echo WRITTEN'
$SFP 'md5sum /dev/mtd2; rm -f /tmp/new-image0.bin'                        # <IMAGE_MD5>  /dev/mtd2
```

The `grep` writes only if mtd2 really is the 6 MB `image0` slot, so the running slot is never overwritten.

### 12. Switch to the custom firmware (stick)

```sh
fw_setenv next_active 0
fw_printenv next_active commit      # next_active=0 commit=1
reboot
```

### 13. Check the custom firmware (router / stick)

```sh
> /root/.ssh/known_hosts            # router: the custom firmware has its own fixed keys
ssh sfp                             # own password
sed -n 3p /proc/mtd                 # stick: mtd2 "linux" = running image0
netstat -tln | grep LISTEN          # only port 22
ps | grep -cE '[t]elnetd|[t]httpd|[g]pon_dti'   # 0
fw_printenv commit next_active      # 0 / 0 after first_boot.sh
onu ploamsg                         # curr_state=5 (registered)
```

### 14. Switch back to the stock firmware (stick)

```sh
fw_setenv commit 1; fw_setenv next_active 1; reboot
```

Next login: `> /root/.ssh/known_hosts` on the router, password `SUGAR2A041`.

### 15. Prepare in SFP2, then move to SFP1

Router: point the shortcut at the LAN side while the stick is in SFP2.

```sh
cp /root/.ssh/config /root/ssh-config.pre-switch
sed -i 's/%%br-wan/%%br-lan/' /root/.ssh/config
ethtool sfp2 | grep -E 'Speed|detected'
ping -c 2 <STICK_LL>%br-lan | tail -1
```

Stick (in SFP2, no fiber): steps 12 and 13. Then on the router:

```sh
sed -i 's/%%br-lan/%%br-wan/' /root/.ssh/config
```

Move the stick to SFP1 with the fiber, then on the router:

```sh
ip link set sfp1 down; sleep 2; ip link set sfp1 up
sleep 20
ethtool sfp1 | grep -E 'Speed|detected'     # 2500Mb/s, yes
ifup wan
nslookup google.com 127.0.0.1 | tail -2
curl -so /dev/null https://www.google.com; echo rc=$?
```

If the link or DNS doesn't come up: **power-cycle the router**, wait 5 minutes.

### 16. Clean up after the work (router)

```sh
cp /etc/crontabs/root /root/crontab.pre-cleanup
sed -i '/ont-lock.sh/d' /etc/crontabs/root; /etc/init.d/cron restart
rm -f /root/ont-lock.sh
apk del sshpass squashfs-tools-unsquashfs squashfs-tools-mksquashfs
chmod 700 /mnt/data/sfp-fw
```

### 17. Rewrite image0 if it ever changes (router to stick)

Install `sshpass` again (`apk add sshpass`) for the `$SFP` shortcut, then step 11 with the saved `/mnt/data/sfp-fw/new-image0.bin`.

## Issues and how they were handled

| # | What we saw | What we tried | Cause | Final fix |
| --- | --- | --- | --- | --- |
| 1 | Security changes on the stick **all back after reboot** | Stop/disable services, remove boot links, `passwd` | `/` read-only, `/etc` rebuilt in RAM (step 1) | Custom firmware |
| 2 | Looking for a way to run a script at boot | `/configs/etc`, `cfglnk.sh`, `rc.local`, `configfs.sh`, `lcfgmgr`, `/logs` | Nothing runs from writable areas | Custom firmware (steps 5-11) |
| 3 | `fw_printenv: not found` through `ssh` from the router | | Non-interactive login has a short PATH | Prefix `$P` (step 4) |
| 4 | Stick commands pasted on the router by mistake | | Harmless: they only read | Check the prompt (`ONTUSER@SFP`) before pasting |
| 5 | `ont-lock.sh` did nothing (`rc=0`, no log line) | Detect the stick by `Vendor PN` in `ethtool -m sfp1` | The A shows no `Vendor PN` | Detect by pinging the stick's link-local address |
| 6 | Router script needs the stick's password; key changes every boot | | | `sshpass` + host key check off for that one host (interim only, removed in step 16) |
| 7 | `xz: error reading stored compressor options` | | Nokia stores non-standard xz options; unpacking still worked | Repacked with standard xz; the stick booted it fine |
| 8 | `grep -r` on the unpacked system **hung** | Ctrl+C | Unpacking as root created device files in `root/dev` pointing at the router's real devices | Skip `root/dev` in every search (`-path ./dev -prune`) |
| 9 | Repacked system **8,416 bytes too big** (5,021,696 vs 5,013,280) | | Standard mksquashfs packs less tightly than Nokia's tool | Removed the programs `thttpd`, `gpon_dti_agent`, `telnetd` too (also stronger hardening) |
| 10 | After the test boot, `commit=0`; expected U-Boot to fall back to image1 | | Nokia's `startup.sh` runs `first_boot.sh` when `commit` differs from the active image, which commits it | Rollback is manual (step 14); a boot that fails before Linux still falls back |
| 11 | After the image0 boot: "DNS down", LAN devices offline, router `curl` https `000` | MTU 1400, `curl -k https://1.1.1.1` (rc 0), restart `https-dns-proxy`, back to stock image1 | `rc=6` = names don't resolve: the DNS chain was stuck after many WAN drops, not the firmware | Fixed by #13 |
| 12 | Bezeq's stick back in SFP1: `Link detected: no` | Port-mode commands, reseat | SFP1 kept the A's 2.5 Gbit/s mode | Fixed by #13 |
| 13 | Both #11 and #12 | **Router power cycle** (10 s off) with the stick inserted | | Link up, DNS answers, `rc=0`. **Rule: power-cycle the router after every stick swap, wait 5 min, then check** |
| 14 | "Host identification has changed" warnings | | Stock firmware makes new keys every boot; custom firmware has fixed keys | `> /root/.ssh/known_hosts` once after each firmware change |
| 15 | Retest of the custom firmware (19 Dec) | Prepare in SFP2 without fiber, then move to SFP1 (step 15) | | Everything works; then back to Bezeq's stick by owner choice |

## Lessons

1. **Restart first after swapping hardware.** Issues 11-13 took three days and were fixed by one power cycle.
2. **Read the error code before forming a theory.** `rc=6` meant DNS from the start.
3. **Prepare with the internet still running.** SFP2 let the firmware be switched and checked before the outage window.
4. **Keep the way back ready.** Stock image1 on the stick, Bezeq's stick next to the router, backups on the router.
5. **Never search inside unpacked device files** (issue 8).
