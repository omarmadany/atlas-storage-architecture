# Lab setup: a software RAID 10 array on Alpine Linux

This document records the practical part of the project: building a small RAID 10 array
with `mdadm` on Alpine Linux inside VirtualBox, putting a filesystem on it, mounting it,
writing to it and making it survive a reboot.

The lab is a proof of concept. It shows that the level, the mirroring and the mount
behave as the design in [raid-sizing.md](raid-sizing.md) assumes. It does **not**
replace the sizing: the real counts stay at 92 disks for the checkpoint array and
11 for the cleaned-set array. Four 2 GB virtual disks prove the mechanics, not the scale.

Everything below was done on the live Alpine image in one session. The commands are the
ones that were actually typed, in the order they were typed, including the two mistakes
(missing `e2fsprogs`, then a mount that failed until the `ext4` module was loaded).

## 1. Machine and disks

| Item | Value |
| --- | --- |
| Hypervisor | VirtualBox |
| Guest | Alpine Linux 3.25.1, live image, x86_64 |
| Array members | 4 blank virtual disks of 2 GB: `/dev/sda`, `/dev/sdb`, `/dev/sdd`, `/dev/sde` |
| Left alone | one 8 GB disk, `/dev/sdc` |
| Array device | `/dev/md0`, level RAID 10, `near=2`, 512K chunk, write-intent bitmap |
| Packages | `mdadm` 4.6, `e2fsprogs` 1.47.4, from the Alpine v3.25 **main** repository |

Two details matter for reading the screenshots later:

- The four member disks are `sda`, `sdb`, `sdd`, `sde`. The 8 GB `sdc` sits between them
  in the kernel's naming and was never touched, so the array's fourth member is `sde`,
  not `sdc`.
- The live image runs from RAM. Nothing written to the filesystem of the running system
  survives a reboot, which is why the persistence step in section 5 has to be written
  down by hand.

## 2. Network and installing mdadm

The live image came up with no usable network. `udhcpc` (the DHCP client) was running in a
loop and failing, because the interface was down:

```
udhcpc: read error: Network is down, reopening socket
```

The loop was stopped with `Ctrl+C`, the interface brought up, and DHCP run once in the
foreground with a short timeout:

```sh
ip link set eth0 up
udhcpc -i eth0 -n -t 3 -T 3
```

That produced a lease:

```
udhcpc: broadcasting discover
udhcpc: broadcasting select for 10.0.2.15, server 10.0.2.2
udhcpc: lease of 10.0.2.15 obtained from 10.0.2.2, lease time 86400
```

`10.0.2.15` with server `10.0.2.2` is VirtualBox's default NAT network, so the guest could
now reach the package mirrors.

The live image has no repository configured, so the repository was given on the command
line with `-X` instead of writing `/etc/apk/repositories`:

```sh
apk add mdadm -X https://dl-cdn.alpinelinux.org/alpine/v3.25/main
```

The install pulled 9 packages: `libeconf` 0.8.8-r0, `libblkid` 2.42.4-r3, `libmount` 2.42.4-r3,
`ncurses-terminfo-base` 6.6_p20261114-r0, `libncursesw` 6.6_p20261114-r0, `libsmartcols`
2.42.4-r3, `lsblk` 2.42.4-r3, `mdadm` 4.6-r0 and `mdadm-openrc` 4.6-r0. It ran the `busybox`
trigger and finished with:

```
OK: 12.7 MiB in 37 packages
```

with `mdadm 4.6-r0` as the version that landed.
