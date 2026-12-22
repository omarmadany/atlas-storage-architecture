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

## 3. Creating the array

The array was created in one command. `-l 10` is the level, `-n 4` the number of member
disks, `-c 512` the chunk size in KiB, and the four devices follow:

```sh
mdadm -C /dev/md0 -l 10 -n 4 -c 512 /dev/sda /dev/sdb /dev/sdd /dev/sde
```

`mdadm` then asked one question:

```
To optimize recovery speed, it is recommended to enable write-intent bitmap, do you want to enable it now? [y/N]? y
mdadm: Defaulting to version 1.2 metadata
mdadm: array /dev/md0 started.
```

The write-intent bitmap was enabled, so a disk that drops out can be re-added and only the
dirty regions are resynced instead of the whole member. The metadata is version 1.2, which
is stored at the start of each member.

Immediately after creation the array is resyncing its mirrors:

```sh
cat /proc/mdstat
```

```
Personalities : [raid10]
md0 : active raid10 sde[3] sdd[2] sdb[1] sda[0]
      4188160 blocks super 1.2 512K chunks 2 near-copies [4/4] [UUUU]
      [==========>..........]  resync = 57.3% (2401216/4188160) finish=0.5min speed=52394K/sec
      bitmap: 1/1 pages [4KB], 65536KB chunk

unused devices: <none>
```

Reading that line by line:

| Field | Meaning in this lab |
| --- | --- |
| `active raid10` | the array is assembled and running at level 10 |
| `sde[3] sdd[2] sdb[1] sda[0]` | the four members with their device roles |
| `4188160 blocks` | 4,188,160 KiB = 3.99 GiB usable, i.e. half of the 4 x 2 GB raw |
| `512K chunks 2 near-copies` | a 512K chunk, and each chunk mirrored to a near copy |
| `[4/4] [UUUU]` | 4 of 4 devices present and up, none failed |
| `resync = 57.3%` | the first mirror sync, about half a minute, at roughly 52 MB/s |
| `bitmap: 1/1 pages` | the write-intent bitmap is active |

The usable size is the check that matters: four 2 GB disks give 3.99 GiB, not 8 GB,
because RAID 10 keeps two copies. That is `eta = 0.50`, the same overhead the checkpoint
array pays in the sizing document.

## 4. Filesystem, mount and write test

The first attempt at a filesystem failed, because the live image does not ship
`e2fsprogs`:

```sh
mkfs.ext4 /dev/md0
# -sh: mkfs.ext4: not found
```

So it was installed the same way as `mdadm`, from the v3.25 main repository:

```sh
apk add e2fsprogs -X https://dl-cdn.alpinelinux.org/alpine/v3.25/main
```

which installed `libcom_err` 1.47.4-r0, `e2fsprogs-libs` 1.47.4-r0, `libuuid` 2.42.4-r3
and `e2fsprogs` 1.47.4-r0 (`OK: 13.6 MiB in 41 packages`).

Then the filesystem was created on the array, not on a member disk:

```sh
mkfs.ext4 /dev/md0
```

```
mke2fs 1.47.4 (6-Mar-2025)
Creating filesystem with 1047040 4k blocks and 262144 inodes
Filesystem UUID: 715b7518-6309-4471-a2b6-ad02d2ca06a6
Superblock backups stored on blocks:
        32768, 98304, 163840, 229376, 294912, 819200, 884736

Allocating group tables: done
Writing inode tables: done
Creating journal (16384 blocks): done
Writing superblocks and filesystem accounting information: done
```

The first mount attempt failed:

```sh
mkdir -p /mnt/raid && mount /dev/md0 /mnt/raid && df -h /mnt/raid
# mount: mounting /dev/md0 on /mnt/raid failed: Invalid argument
```

The live kernel had no `ext4` module loaded, so the type could not be resolved. Loading it
and naming the type explicitly fixed it:

```sh
modprobe ext4; mount -t ext4 /dev/md0 /mnt/raid; df -h /mnt/raid
```

```
Filesystem                Size      Used Available Use% Mounted on
/dev/md0                  3.9G      1.0M      3.6G   0% /mnt/raid
```

`3.9G` is the 4,188,160 KiB from `/proc/mdstat`, and `1.0M` is the ext4 metadata the
`mkfs` just wrote. The write test was a single file written and read back:

```sh
echo "raid10 ok" > /mnt/raid/test.txt
cat /mnt/raid/test.txt
```

```
raid10 ok
```

## 5. Persistence across a reboot

Two things are needed for the array to come back on its own: the array definition, and the
mount.

**Array definition.** `mdadm --detail --scan` prints an `ARRAY` line that can be appended to
`/etc/mdadm.conf`. The line written in the lab was:

```
ARRAY /dev/md0 metadata=1.2 UUID=032d8ff5:5f96f130b:89525b31:eed26acd
```

The UUID is the array's, so `mdadm` finds the members by UUID at boot instead of by device
name. That matters because `/dev/sda` and friends can be renamed between boots.

**Mount.** One line in `/etc/fstab`, after the distribution's own entries:

```
/dev/md0        /mnt/raid       ext4    defaults        0 2
```

`defaults` for options, and `0 2` for dump and fsck order.

After the resync finished, `/proc/mdstat` showed the bitmap drained and no resync running:

```
md0 : active raid10 sde[3] sdd[2] sdb[1] sda[0]
      4188160 blocks super 1.2 512K chunks 2 near-copies [4/4] [UUUU]
      bitmap: 0/1 pages [0KB], 65536KB chunk
```

**The caveat.** Alpine's live image keeps the root filesystem in RAM, so `/etc/mdadm.conf`
and `/etc/fstab` are lost on reboot. Writing those two files shows the correct content and
the correct syntax, and on an installed system they are what makes the array assemble and
mount automatically. In the lab session itself, the array had to be re-created after a
reboot. The report says exactly this: a live system does not keep the configuration.

## 6. What the lab does not cover

- **Scale.** Four 2 GB disks, not the 92 disks of the checkpoint array. The lab checks the
  level and the mount, not the IOPS arithmetic.
- **A real disk failure.** No member was pulled during the session, so a degraded rebuild
  was not timed. The sizing assumes a rebuild on 12 TB disks takes hours; that figure comes
  from the design discussion, not from this lab.
- **The write penalty.** The lab shows that RAID 10 mirrors (half the raw space is usable);
  it does not measure the 7,200 IOPS that drive the checkpoint sizing. Virtual disks on one
  host would not produce a meaningful number.

## 7. Screenshots

Three screenshots were taken during the session. They are stored in
[`screenshots/`](screenshots/) and are also referenced from the repository README.

**Figure 1. Network up, mdadm installed, array created, `/proc/mdstat`.**
The `udhcpc` loop, `ip link set eth0 up`, the DHCP lease, `apk add mdadm` from the v3.25
main repository, the `mdadm -C` command, and `/proc/mdstat` showing `raid10` with
`[4/4] [UUUU]`, 512K chunks, 2 near-copies and the write-intent bitmap while the first
resync runs at 57%.

![Network up, mdadm installed, array created and /proc/mdstat showing raid10 with 4 of 4 devices in sync](screenshots/01-array-create-mdstat.jpg)

**Figure 2. ext4 on the array, mounted, with `df -h`.**
The tail of the `mdadm` install, the array creation and `/proc/mdstat` again, then
`mkfs.ext4` missing, `apk add e2fsprogs`, `mkfs.ext4 /dev/md0` (1,047,040 blocks,
262,144 inodes, UUID 715b7518-…), the failed mount, `modprobe ext4`, the successful mount
and `df -h` showing 3.9 GB total and 3.6 GB available on `/mnt/raid`.

![ext4 created on /dev/md0 and mounted at /mnt/raid after loading the ext4 module](screenshots/02-ext4-mount-df.jpg)

**Figure 3. Persistence: `/etc/mdadm.conf` and `/etc/fstab`.**
The `ARRAY /dev/md0 metadata=1.2 UUID=…` line that `mdadm --detail --scan` wrote to
`/etc/mdadm.conf`, the `/dev/md0 /mnt/raid ext4 defaults 0 2` line in `/etc/fstab`, and
`/proc/mdstat` with the bitmap drained to `0/1 pages` after the resync finished.

![mdadm.conf ARRAY line, fstab entry for /dev/md0 and /proc/mdstat after the resync](screenshots/03-persistence-mdadm-conf-fstab.jpg)
