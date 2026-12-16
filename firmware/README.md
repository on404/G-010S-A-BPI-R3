# Firmware

| File | IMAGEVERSION | SOFTWAREVERSION | BUILDDATE | Size (bytes) | MD5 |
| --- | --- | --- | --- | --- | --- |
| [3FE46398CGCB82.bin](3FE46398CGCB82.bin) | 3FE46398CGCB82 | CGC.B82p01 | 20210304_0951 | 6291456 | 58863d7b42471a51e1447b2359ca8f40 |

SHA-256: `c7d446e6aa01ead9f6c6ab3ea59b3a2f68f694de88f675d5a4228a99af8ecd32`

## Where it comes from

This is the firmware that was on image0 of a Nokia G-010S-A bought on AliExpress (EEPROM part `3FE46541AA`), dumped from the stick with:

```sh
ssh sfp "cat /dev/mtd2" > mtd2.bin
```

It is newer than every image in the [hwti/G-010S-A](https://github.com/hwti/G-010S-A) archive, whose newest is `3FE46398BGCB22` (BGC.B22, 20210125_1451).

## What it contains

- A u-boot legacy uImage (`SFP_7.5.3`, Linux/MIPS, LZMA kernel, 1212712 bytes, built 2021-03-04), followed by an xz squashfs root filesystem at offset 1212776. The rest of the 6 MiB partition is `0xFF` padding.
- `/usr/etc/buildinfo` in the root filesystem reports `ONT_TYPE=g010sa`, `PON_MODE=GPON`, `IMAGEVERSION=3FE46398CGCB82`, `SOFTWAREVERSION=CGC.B82p01`, `BUILDDATE=20210304_0951`.

Before publishing, the raw image and all 515 files in its root filesystem were scanned for the source stick's MAC address and GPON serial numbers, as text and as raw bytes. None were found: the stick's identity lives in the separate `ri` partition (mtd8), which is not published here.

## Behavior seen with this firmware

- No reply at the documented `192.168.1.10`; reachable over its IPv6 link-local address.
- SSH (dropbear 2016.74) works only with `diffie-hellman-group1-sha1`, `ssh-rsa`, `aes128-cbc`, `hmac-sha1`.
- The web UI offers only Password, SLID Configuration and Factory Default.

## Flashing it

Same as Step 6 of the [main guide](../README.md#step-6-flash-image1): write it to the slot that is not running, then run `update_env_flag 0` (if written to image0) or `update_env_flag 1` (if written to image1), and reboot.

## Notice

This firmware is Nokia's software and remains theirs. It is shared, as in other community archives, so owners of this hardware can restore or compare their sticks. Use at your own risk.
