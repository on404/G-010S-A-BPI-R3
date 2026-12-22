# Session brief

A Nokia G-010S-A now carries the fiber connection in place of the ISP's own GPON module: registered (state O5), with IPv4 and DNS working. Everything was done from a BPI-R3 alone. The step-by-step guide is in the [README](../README.md); the full record is in [session-log.md](session-log.md).

Personal identifiers are replaced with placeholders, listed in the [README](../README.md#placeholders).

## Goal

Install different firmware on a Nokia G-010S-A GPON stick from a Banana Pi BPI-R3 running OpenWrt 25.x, then use the stick with the ISP, Bezeq (Israel). The stick was bought on AliExpress; the ISP's own module is a Nokia `3FE49476AB`.

## Outcome

- Firmware downgraded from `3FE46398CGCB82` to `3FE46398BGCB22` (image1, committed). CGCB82 kept in image0.
- Stick set to auto 1/2.5 Gbit/s (`sgmii_mode 5`); it links at 2.5 Gbit/s with no extra commands.
- GPON serial changed to the serial of Bezeq's module; Bezeq accepted it without a SLID, VLAN or other change.
- Full backup of all 11 stick partitions saved off the router.
- Security review (16 Dec): the stock stick listens on telnet with no login, web, a GPON debug agent and SSH with a public password; Bezeq's stick answers only ping. Changes on the running stick are lost at reboot (`/etc` in RAM).
- Hardened custom firmware built on the router from BGCB22 and written to image0 (16 Dec): only SSH 22, own password, fixed host keys. Tested in service on 19 Dec ([hardening.md](hardening.md), [custom-firmware.md](custom-firmware.md)).
- 19 Dec: Bezeq's stick put back in SFP1 by owner choice; the G-010S-A is the hardened spare.

## What made it hard

- The kernel's SFP quirk for part `3FE46541AA` configures the port for 2500base-X while the stick ran at 1 Gbit/s, leaving the link down (`NO-CARRIER`). Fixed with `ethtool` (1000base-X only, then `autoneg off`).
- The stick did not answer at the documented `192.168.1.10`. It was reached over its IPv6 link-local address, found from its MAC.
- The stick's 2016 dropbear SSH server worked with OpenSSH 10.6 only with one exact set of old algorithms.
- The firmware first downloaded as a GitHub web page; `curl -L` with the raw file link fixed it.

## Mistakes made by the assistant during the session

- Assumed `192.168.1.10` without checking, more than once.
- Said at first that the kernel only allowed 2.5 Gbit/s; `ethtool` later showed 1000baseX was supported, only not advertised.
- Gave a wrong `ethtool` mode code (`0x20000`), `ssh-dss` (removed in OpenSSH 10), a `%` that needed `%%`, `ip-full` instead of `ip-bridge`, and `opkg` before learning the router ran OpenWrt 25.x.

## Key findings

| Problem | Cause | Fix |
| --- | --- | --- |
| sfp2 `NO-CARRIER` | Kernel quirk for `3FE46541AA` advertises 2500base-X; stick ran 1000base-X | `ethtool -s sfp2 advertise 0x20000000000` |
| Link up, almost no packets (rx_packets 2) | In-band auto-negotiation mismatch | `ethtool -s sfp2 autoneg off` (rx_packets rose to 34, MAC learned) |
| No reply at 192.168.1.10 | This unit's firmware did not use that address | IPv6 link-local address, derived from the MAC |
| SSH `Connection reset` in key exchange | dropbear 2016.74 vs OpenSSH 10.6 | `diffie-hellman-group1-sha1`, `ssh-rsa`, `aes128-cbc`, `hmac-sha1` |
| No firmware page in the web UI | Web UI offers only Password, SLID, Factory Default | Flash over SSH with `mtd write` |
| Firmware MD5 wrong, file 167 KB | `/blob/` link saved GitHub's web page | `curl -L` from raw.githubusercontent.com |
| Commands not found over one-line ssh | Non-interactive shell lacks the full PATH | Add `PATH=...`, or log in interactively |
| Link fix lost at every reinsert | `ethtool` settings are not saved | `fw_setenv sgmii_mode 5` on the stick |
| ISP registration | ISP checks the GPON serial | `ritool` serial copied from the ISP module; state O5, no SLID needed |
