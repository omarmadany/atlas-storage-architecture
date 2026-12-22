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
