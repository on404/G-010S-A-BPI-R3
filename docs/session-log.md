# Session log

Every step of the session in the order it happened, from the first question to a working connection. Dates are omitted. Personal identifiers are replaced with placeholders, listed in the [README](../README.md#placeholders).

| # | Action | Result |
| --- | --- | --- |
| 1 | Asked how to flash `3FE47111AGAA92` or `3FE46398BGCB22` onto the G-010S-A from the BPI-R3 | `3FE47111AGAA92` not found in any community archive; BGCB22 recommended |
| 2 | First flashing guide written | Assumed IP `192.168.1.10` (later proved wrong for this unit) |
| 3 | Asked for a route with no firmware file on the PC | Router-only section added (download on the router, copy to the stick) |
| 4 | Asked the assistant to send the firmware | `3FE46398BGCB22.bin` from hwti/G-010S-A: 6291456 bytes, MD5 `40b5b3755e6b6c90ccec2cdd9cf721d7` |
| 5 | Could not open README.md on GitHub | README sent and summarized, including `sgmii_mode 5` |
| 6 | `dmesg \| grep -i sfp` | `sfp sfp-2: module ALCATELLUCENT 3FE46541AA rev 0001 sn <VENDOR><STICK_SERIAL_HEX>` |
| 7 | `ip link show sfp2` | `NO-CARRIER`, `state LOWERLAYERDOWN` |
| 8 | `dmesg` link mode | `sfp2: configuring for inband/2500base-x link mode` |
| 9 | `ethtool -s sfp2 speed 1000 duplex full autoneg off` | Still down; `sfp-2: Unable to ascertain link mode`, `selection of interface failed` |
| 10 | Using SFP1 suggested | SFP1 holds the ISP module; not used, to keep the internet up |
| 11 | `ethtool -s sfp2 autoneg on advertise 0x20000` | `Cannot set new settings: Invalid argument` (wrong mode code) |
| 12 | Kernel source checked | Quirk for `3FE46541AA` adds 2500base-X; assistant wrongly concluded 1 Gbit/s was impossible on the BPI-R3 |
| 13 | User asked if the assistant was 100% sure; `ethtool sfp2` | Supported: `2500baseX/Full` and `1000baseX/Full`; only 2500 advertised |
| 14 | `ethtool -s sfp2 advertise 0x20000000000` | `sfp2: Link is Up - 1Gbps/Full`, `Link detected: yes` |
| 15 | Ping `192.168.1.10` | No reply; user pointed out that the IP was never confirmed |
| 16 | `ip neigh`, `tcpdump` | Stick not seen |
| 17 | `ethtool -m sfp2` (EEPROM dump) | Firmware string `3FE46398CGCB82` at offset 0x190: newer than BGCB22; user chose to downgrade |
| 18 | `/sys/class/net/sfp2/statistics/rx_packets` | 2 packets (BusyBox `ip` has no `-s`) |
| 19 | `brctl showmacs`, `bridge fdb` | Empty, then `bridge: not found`; `apk add ip-full`, then `apk add ip-bridge` (router on OpenWrt 25.x) |
| 20 | `bridge fdb show dev sfp2` | Empty: no MAC learned |
| 21 | `ethtool -s sfp2 autoneg off` | Link stays up at 1000Mb/s; rx_packets 34; `<STICK_MAC> master br-lan` learned |
| 22 | `ping -6 ff02::1%br-lan`, `ip neigh` | `<STICK_LL> dev br-lan lladdr <STICK_MAC> router STALE` |
| 23 | `apk add openssh-client`; ssh over IPv6 | `Connection reset` during key exchange; server `dropbear_2016.74` |
| 24 | ssh with extra legacy options | `Bad key types '+ssh-rsa,ssh-dss'`; ssh-dss removed; still reset after `expecting SSH2_MSG_KEX_ECDH_REPLY` |
| 25 | `wget` of the stick's web page over IPv6 | "GPON Home Gateway" page answers |
| 26 | `socat` forward from router port 8080 to the stick | Worked; assistant had first wrongly given `192.168.1.1` as the router's address |
| 27 | Pull-out ping test | Address answers with the stick in, stops when it is out: it is the stick, not the ISP device |
| 28 | Web login `adminadmin` / `ALC#FGU` | Menu: Password, SLID Configuration, Factory Default only |
| 29 | ssh with `diffie-hellman-group1-sha1`, `ssh-rsa`, `aes128-cbc`, `hmac-sha1` | Password prompt; logged in with `SUGAR2A041` |
| 30 | `upgradestatus`, `cat /proc/mtd`, `onu gtcsng` | image0 `3FE46398CGCB82` running, image1 `3FE46398BFIB36`; 11 partitions; serial = stick's original |
| 31 | Backup loop with `ssh sfp` | `Could not resolve hostname sfp` (config not created), then `percent_expand: unknown key %b`; fixed with `%%br-lan` |
| 32 | Backup loop | All 11 partitions saved; sizes match `/proc/mtd` |
| 33 | `curl` of the `/blob/` link | 167162-byte web page, MD5 `e78b33882a7898b729369b4785a1c1f1`; `/raw/` without `-L` gave 0 bytes; `wget` timed out |
| 34 | `curl -L` from raw.githubusercontent.com | 6291456 bytes, MD5 `40b5b3755e6b6c90ccec2cdd9cf721d7` |
| 35 | Copy to stick, `mtd write /tmp/image.bin image1`, `update_env_flag 1`, `reboot` | `current running image is image1`, `image1_version=3FE46398BGCB22` |
| 36 | `upgradestatus` with PATH | `next_active=1`, `commit=1`, `boot_fail=0` |
| 37 | `fw_setenv sgmii_mode 5`, reboot, reinsert | sfp2 `Speed: 2500Mb/s`, `Link detected: yes`, ping OK |
| 38 | `dmesg`, `ethtool -m sfp1` on the ISP module | `module NOKIA 3FE49476AB rev 0001 sn <VENDOR><ISP_SERIAL_HEX>`; same serial in GPON form at EEPROM 0x1E8 |
| 39 | `ritool set OperatorID 0000`, `MfrID <VENDOR>`, `G984Serial <ISP_SERIAL_HEX>`, `YPSerialNum <ISP_SERIAL_HEX>`; reboot | `onu gtcsng` shows the ISP serial |
| 40 | `uci get network.wan.device` | `br-wan` (first try failed: `<wan>` typed literally, `-ash: can't open wan`) |
| 41 | Stick moved to SFP1 with the fiber; `onu ploamsg` in an interactive login | `errorcode=0 curr_state=5 previous_state=4` (one-line ssh gave `onu: not found`) |
| 42 | `ifstatus wan`, `ping 1.1.1.1`, `ping google.com` | All working |
| 43 | Guide rewritten; brief and log written | Done |
| 44 | Security review of the stick vs Bezeq's: `netstat -tln`, `ls /etc/init.d/`, `cat /etc/passwd` on the stick | Ports 22, 23 (telnet, no login), 80, 9000; only account `ONTUSER`. Bezeq's stick answers ping only |
| 45 | `disable` + `stop` for telnet, thttpd, DTI agent; `killall telnetd thttpd`; `rm /etc/rc.d/S50thttpd.sh` | Only port 22 left, until reboot |
| 46 | SSH shortcut changed to `%%br-wan`; `passwd` on the stick; stick rebooted | New host key; new password rejected, default works; all services back |
| 47 | `mount`, `df`, `/proc/mtd`, `/proc/cmdline` | `/` read-only squashfs, `/etc` tmpfs 32 MB, no overlay: changes can't persist |
| 48 | Search for a boot hook in `/configs` (`cfglnk.sh`, `rc.local`, `configfs.sh`, `lcfgmgr`) | None |
| 49 | Bezeq's stick put back in SFP1 | No link |
| 50 | Interim `ont-lock.sh` on the router (`sshpass`, cron every 5 min) | `closed 3 port(s)` within 5 min of each stick boot |
| 51 | Stock image1 copied to the router, unpacked, services removed, own password and fixed keys set, repacked, written to image0 ([custom-firmware.md](custom-firmware.md)) | First repack 8,416 bytes too big; programs removed too; image fits |
| 52 | `fw_setenv next_active 0`, reboot | Only port 22, own password, fixed key; `first_boot.sh` committed image0 |
| 53 | DNS down (`rc=6`), Bezeq's stick no link (16-19 Dec) | MTU, DNS proxy restart, back to stock: no change |
| 54 | Router power cycle with the stick inserted | Link up, DNS answers. Rule: power-cycle after every stick swap |
| 55 | `ont-lock.sh`, `sshpass` and squashfs tools removed; `chmod 700 /mnt/data/sfp-fw` | Clean |
| 56 | Custom firmware prepared in SFP2 without fiber, moved to SFP1 | Registered (`curr_state=5`), internet works |
| 57 | Bezeq's stick put back in SFP1 by owner choice | The G-010S-A is the hardened spare |
