# Glossary

Terms used across the report and these documents, defined the way they are used here.

**Anti-pattern.** A design choice that looks reasonable and is wrong for the workload. The
report's list is in [risks-and-lifecycle.md](risks-and-lifecycle.md).

**Archive tier.** Storage kept for the rules and almost never read. A restore takes hours,
which is why no running job may read it.

**Bitmap (write-intent bitmap).** A map of which regions of an array have changed since the
last resync. After a disk drops out and is re-added, only the dirty regions are resynced
instead of the whole member. Enabled on the lab array.

**Block storage.** Storage addressed in fixed-size blocks, attached to one machine, with the
lowest delay. Used here for the checkpoint array.

**Capacity-bound.** An array whose disk count is decided by capacity rather than by IOPS. The
cleaned-set array is capacity-bound (11 disks for capacity, 10 for IOPS).

**Checkpoint.** A saved copy of a model's weights during training, written every few minutes
so a job can resume. 50 TB in this case, write-heavy (20% read, 80% write).

**Chunk.** The unit a RAID 10 array stripes across its mirrors. 512K in the lab.

**Cold object.** Object storage for data that is rarely read but still opens at once. $2.50
per TB per month in the course price list, the same as archive because there is no separate
archive price.

**Erasure coding RS(8,3).** Each object is cut into 8 data pieces and 3 parity pieces, placed
on different disks or servers. The object survives any 3 lost pieces. Overhead `11 / 8 =
1.375`, against 3.0 for three full copies and 1.4 for RS(10,4).

**`eta` (space efficiency).** `U / n`, the share of raw disks that holds data. 0.50 for
RAID 10, 0.82 for the 11-disk RAID 6 array.

**Egress.** Data leaving a cloud provider's network, billed per GB. The reason training runs
in the same region as the data.

**ext4.** The Linux filesystem used on the lab array. 1,047,040 4K blocks and 262,144 inodes
on 3.99 GiB.

**FSx for Lustre.** AWS's parallel file system, able to read directly from S3 at high
throughput. The service that stops the GPUs waiting for the cleaned sets.

**GPU-hour.** One GPU running for one hour, the unit the spot fleet is billed in. Assumed at
$1.50 here, used only for the checkpoint-streaming saving.

**Hot block.** Block storage for data in constant use. $20 per TB per month, the most
expensive class in the model.

**Hybrid cloud.** Part of the system on the company's own hardware, part in a public cloud.
Here: active checkpoints on the cluster's own NVMe array, the rest on AWS.

**IaaS / PaaS.** Infrastructure as a service (you run the machine) and platform as a service
(the provider runs it). The checkpoint array is IaaS, S3 and the managed index are PaaS.

**IOPS.** Input/output operations per second. The unit of the peak load, and the reason the
checkpoint array is 92 disks instead of 8.

**Lifecycle rule.** A declarative rule that moves objects between storage classes as they age
or stop being read. The mechanism behind the 82% to 85% saving.

**Logical TB vs raw TB.** Logical is the dataset as the application sees it; raw is what the
disks must hold after protection. `raw = logical x overhead`.

**Managed service.** A provider-run service that already handles replication, snapshots,
upgrades and failure. Used for the vector index.

**`mdadm`.** The Linux software RAID tool. Version 4.6 in the lab.

**`/proc/mdstat`.** The kernel's live view of software RAID arrays: level, members, state
(`[UUUU]`), size, chunk, and any running resync.

**Metadata version 1.2.** The `mdadm` superblock layout used in the lab, stored at the start
of each member.

**`near=2`.** A RAID 10 layout where both copies of a chunk sit on nearby devices. The lab
array reports `2 near-copies`.

**Object Lock.** An S3 feature that makes objects immutable for a set period. Used for the
cross-region backup so a bad delete cannot reach it.

**Object storage.** Storage addressed by key over HTTP, which grows without a limit and bills
only for what is used. Used for the lake, the archive and the older checkpoints.

**Overhead.** The multiplier from logical to raw capacity: 2.0 for mirroring, `11 / 9 = 1.222`
for RAID 6 on 11 disks, `11 / 8 = 1.375` for RS(8,3).

**Parallel file system.** A file system that spreads one file across many servers so many
readers get the throughput of all of them. Needed by the cleaned sets, because every job
reads the same version at once.

**RAID 5 / RAID 6 / RAID 10.** Parity and mirroring levels. Write penalties of 4, 6 and 2
respectively: the number that decides the checkpoint array.

**Resync.** The process of copying data onto a new or re-added member to restore redundancy.
The lab's first resync ran at 57% with about half a minute left.

**Spot instance.** Cloud compute that can be reclaimed with short notice at a lower price.
The reason the checkpoint streaming copy exists.

**Tier.** How often data is used and how fast it must open: hot, warm, cold, archive. The
storage class gives the price.

**Vector database / vector index.** 2 TB of embeddings plus the index used for search.
Queried on every search, updated in place, and therefore run as a managed service.

**Write penalty (WP).** The number of disk operations one small write costs at a given RAID
level: 2 for RAID 10, 4 for RAID 5, 6 for RAID 6. It appears directly in
`n x I >= R + W x WP`.

**Write-bound.** An array whose disk count is decided by IOPS rather than capacity. The
checkpoint array is write-bound: capacity asks for 8 disks, the write path for 92.
