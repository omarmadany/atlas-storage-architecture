# RAID sizing: from capacity and IOPS to a disk count

This document is the arithmetic behind the two block and file arrays in the design: the
checkpoint array (RAID 10) and the cleaned-set array (RAID 6). Every number here is the
one used in the report and in [cost-model.md](cost-model.md); nothing is rounded for
display except where noted.

The point of the exercise is that the answer is not always "how much space do I need".
For the checkpoints, capacity asks for 8 disks and the write path asks for 92.

## 1. Symbols and the three relations

| Symbol | Meaning |
| --- | --- |
| `C` | usable capacity |
| `U` | number of data disks |
| `d` | size of one disk |
| `n` | total number of disks (data plus parity or mirror) |
| `R` | read IOPS at peak |
| `W` | write IOPS at peak |
| `I` | random IOPS per disk |
| `WP` | write penalty of the RAID level |
| `eta` | space efficiency, `U / n` |

The three relations used in every calculation:

```
C   = U x d
eta = U / n
n x I >= R + W x WP
```

The method is always the same three steps:

1. **Disks for capacity.** Solve `C = U x d` for `U`, round up, then convert `U` to `n`
   for the level: `n = 2U` for RAID 10, `n = U + 1` for RAID 5, `n = U + 2` for RAID 6.
2. **Disks for IOPS.** Solve `n x I >= R + W x WP` for `n` and round up.
3. **Take the larger**, then round by the rule of the level (RAID 10 needs an even count).

The larger of the two numbers names the array. If IOPS wins, the array is *write-bound*
(or read-bound); if capacity wins, it is *capacity-bound*.

The write penalty is the reason the two cases behave differently. One small write on
RAID 5 costs four disk operations (read old data, read old parity, write new data, write
new parity), so `WP = 4`. RAID 6 has two parity blocks, so `WP = 6`. RAID 10 writes to two
disks only, so `WP = 2`.

## 2. Inputs and where they come from

The case gives the dataset sizes and nothing else, so the rest are assumptions. They are
stated here because every result depends on them:

| Input | Value | Why |
| --- | --- | --- |
| Disk size, checkpoint array | 16 TB | largest nearline HDD that is still cheap per TB |
| Disk size, cleaned-set array | 12 TB | a file array trades capacity for throughput |
| IOPS per disk (`I`) | 80 | course assumption; real NVMe drives give far more |
| Peak load, checkpoints | 4,000 IOPS, 20% read / 80% write | a checkpoint is written and almost never read back |
| Peak load, cleaned sets | 600 IOPS, 95% read / 5% write | a cache sits in front of the file system and jobs only read |
| Logical size, checkpoints | 50 TB | from the case |
| Logical size, cleaned sets | 100 TB | from the case |

The 80 IOPS per disk is the one assumption that inflates both arrays. With real NVMe
numbers the disk count would collapse to the capacity count. It is kept so that every
step can be checked by hand.

## 3. Example 1: model checkpoints (write-bound, RAID 10)

**Given.** 50 TB of checkpoints, `d = 16 TB`, peak 4,000 IOPS at 20% read and 80% write,
`WP = 2`.

```
R = 4,000 x 0.20 = 800 read IOPS
W = 4,000 x 0.80 = 3,200 write IOPS
```

**Disks for capacity.** RAID 10 keeps half the disks as copies, so `U = n / 2` and
`C = U x d`.

```
U >= 50 / 16 = 3.125  ->  U = 4
n(capacity) = 2 x 4 = 8
```

**Disks for IOPS.**

```
n x 80 >= R + W x WP = 800 + 3,200 x 2 = 800 + 6,400 = 7,200
n >= 7,200 / 80 = 90
```

**Take the larger and round.**

```
n = max(8, 90) = 90   ->  RAID 10 needs an even number  ->  n = 92
```

**Check.**

```
U = 92 / 2 = 46
C = 46 x 16 = 736 TB          (>= 50 TB, so capacity is satisfied many times over)
eta = 46 / 92 = 0.50
IOPS = 92 x 80 = 7,360        (>= 7,200, so the write path is satisfied)
```

**Result.** 92 disks. Capacity alone needs 8; the write path needs 92. The array is
write-bound by a factor of more than ten.

### The same load on RAID 5 and RAID 6

Keeping `R = 800` and `W = 3,200` and changing only `WP` shows why a write-heavy dataset
cannot use parity RAID:

| RAID level | WP | `R + W x WP` | `n` for IOPS | Final `n` |
| --- | --- | --- | --- | --- |
| RAID 10 | 2 | 800 + 6,400 = 7,200 | 7,200 / 80 = 90 | **92** (even) |
| RAID 5 | 4 | 800 + 12,800 = 13,600 | 13,600 / 80 = 170 | **170** |
| RAID 6 | 6 | 800 + 19,200 = 20,000 | 20,000 / 80 = 250 | **250** |

RAID 5 would need 170 disks and RAID 6 would need 250, against 92 for RAID 10. Each extra
parity block adds another disk operation to every small write, and the disk count follows
the write penalty almost linearly. The mirroring cost of RAID 10 (half the raw space) is
the cheap side of this trade for a job that must never wait on a disk.

## 4. Example 2: cleaned training sets (capacity-bound, RAID 6)

**Given.** 100 TB of cleaned sets, `d = 12 TB`, peak 600 IOPS after caching at 95% read and
5% write, `WP = 6`.

```
R = 600 x 0.95 = 570 read IOPS
W = 600 x 0.05 = 30 write IOPS
```

**Disks for capacity.** RAID 6 uses two disks for parity, so `n = U + 2`.

```
U >= 100 / 12 = 8.33  ->  U = 9
n(capacity) = 9 + 2 = 11
```

**Disks for IOPS.**

```
n x 80 >= 570 + 30 x 6 = 570 + 180 = 750
n >= 750 / 80 = 9.375  ->  n(IOPS) = 10
```

**Take the larger and round.**

```
n = max(11, 10) = 11   ->  RAID 6 needs at least 4 disks, so no further rounding
```

**Check.**

```
U = 9
C = 9 x 12 = 108 TB           (>= 100 TB)
eta = 9 / 11 = 0.82
IOPS = 11 x 80 = 880          (>= 750)
```

**Result.** 11 disks, sized by capacity. Here the two limits are close: 11 disks for space
and 10 for IOPS, so the array is only just capacity-bound.

The cleaned sets are the opposite case from the checkpoints: written once per version and
then read by every job at once, so the write penalty barely matters and capacity matters a
lot. RAID 6 also survives two failed disks, which matters with 12 TB drives, because a
rebuild takes hours and a second disk can fail during it.

## 5. Both results side by side

| | Checkpoints | Cleaned sets |
| --- | --- | --- |
| Level | RAID 10 | RAID 6 |
| Logical size | 50 TB | 100 TB |
| Disk size | 16 TB | 12 TB |
| Peak IOPS | 4,000 (20 / 80) | 600 (95 / 5) |
| `WP` | 2 | 6 |
| `n` for capacity | 8 | 11 |
| `n` for IOPS | 90 | 10 |
| Final `n` | **92** | **11** |
| `eta` | 0.50 | 0.82 |
| Bound by | write IOPS | capacity |

Both arrays end up with far more usable space than the dataset needs: 736 TB for a 50 TB
dataset, and 108 TB for a 100 TB dataset. That is the price of protection plus the course
assumption of 80 IOPS per disk. The lab in [lab-setup.md](lab-setup.md) is the small
physical check that RAID 10 really does halve the raw space: four 2 GB disks give 3.99 GiB.
