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
