# Cloud Storage Architecture for a 732 TB AI Training Platform

A storage design for an AI startup: profile its five datasets, size the RAID arrays from capacity and IOPS, put each tier where it is cheapest, and price the whole system per month. Final project for AIE431 Cloud Storage Infrastructure, Case C, December 2026.

## At a glance

| Metric | Result |
| --- | --- |
| Data designed for | **732 TB** across **5 datasets**, from a 500 TB raw lake down to a 2 TB vector index |
| Checkpoint array | **92 disks on RAID 10** (write-bound: capacity asks for 8, the 7,200 IOPS of the write path ask for 90) |
| Cleaned-set array | **11 disks on RAID 6** (capacity-bound: 100 TB at 12 TB per disk) |
| Monthly cost | **$5,140** in a training month against **$29,280** for the all-hot-block baseline |
| Saving | **82.4%** in a training month, 85.3% in an idle month, 85.1% across the year |

## Decisions and why

| Decision | Why |
| --- | --- |
| **RAID 10 for the checkpoint array** | Checkpoints are the only write-heavy dataset: 4,000 peak IOPS at 80% writes. RAID 10 has a write penalty of 2, RAID 6 has 6, so the same load needs 250 disks on RAID 6 and 92 on RAID 10. Half the raw space goes to the mirror, which is the right trade for a job that must never wait on a disk. |
| **RAID 6 for the cleaned training sets** | Written once per version, then read by every job at once. Write penalty hardly matters, capacity matters a lot, and RAID 6 survives two failed disks, which is what you need with 12 TB drives where a rebuild takes hours. |
| **Erasure coding RS(8,3) for the lake and the archive** | 600 TB is written once and read in long streams, so the small-update penalty of erasure coding never applies. Overhead is 11 / 8 = 1.375 against 3.0 for three full copies, and repairing one lost fragment reads 8 survivors instead of 10. |
| **A managed vector service for the index** | 2 TB updated in place and queried on every search. A self-hosted index on one machine turns a failure into a multi-hour rebuild with search down; a managed service makes it a restore. OpenSearch Serverless, or Aurora PostgreSQL with pgvector when the team wants SQL next to the search. |

## What this demonstrates

- **Capacity planning**: usable capacity, parity and mirror overhead, and the disk count that follows from each RAID level.
- **IOPS sizing**: peak read and write IOPS converted into a disk count through the write penalty, and the crossover point where IOPS rather than capacity sets the size.
- **Write penalty analysis**: WP 2, 4 and 6, and the 92 / 170 / 250 disk spread for one workload on RAID 10, 5 and 6.
- **Tiering**: hot, cold and archive classes with lifecycle rules, so 732 TB does not sit on hot block storage.
- **Cost modelling**: raw TB from logical TB and protection overhead, priced per storage class, against a baseline and across a year of training and idle months.
- **Disaster recovery**: what can be rebuilt and what cannot, cross-region copies under Object Lock, a five-minute RPO on checkpoints by streaming every write to S3, and restore time as a design constraint (no running job reads archive).

## What is in this repo

| File | What it is |
| --- | --- |
| `report/AIE431-Case-C-Report.pdf` | The full report, 11 pages with the lab appendix |
| `report/AIE431-Case-C-Report.docx` | Editable source of the report |
| `slides/AIE431-Case-C-Slides.pdf` | The 10-slide presentation |
| `slides/AIE431-Case-C-Slides.pptx` | Editable source of the deck |
| `docs/lab-setup.md` | The lab, step by step: the VM, the disks, the array, ext4, the mount and the persistence |
| `docs/raid-sizing.md` | Both arrays sized from capacity and IOPS, with the RAID 5 and RAID 6 comparison |
| `docs/cost-model.md` | Overheads, prices, the tier-matched month, the baseline and the saving |
| `docs/risks-and-lifecycle.md` | The anti-patterns this design avoids, the lifecycle rules and the other risks |
| `docs/glossary.md` | Every term used in the report, defined as it is used here |
| `docs/screenshots/` | The three lab screenshots |

## Documentation

The design is also written up in `docs/`, one file per subject, so each part can be read or corrected on its own:

| Document | What it covers |
| --- | --- |
| [docs/lab-setup.md](docs/lab-setup.md) | The RAID 10 lab on Alpine in VirtualBox: machine and disks, network, `mdadm` install, array creation and `/proc/mdstat`, ext4 and mount, the write test, persistence, and what the lab does not prove |
| [docs/raid-sizing.md](docs/raid-sizing.md) | The three relations, the inputs and where they come from, the checkpoint array (write-bound, 92 disks) and the cleaned-set array (capacity-bound, 11 disks) |
| [docs/cost-model.md](docs/cost-model.md) | Overheads and course prices, the tier-matched month for a training month and an idle month, the all-hot baseline, the 82% to 85% saving, and the cross-region backup |
| [docs/risks-and-lifecycle.md](docs/risks-and-lifecycle.md) | The nine anti-patterns with what each one costs, the lifecycle rules per dataset, and the other risks |
| [docs/glossary.md](docs/glossary.md) | RAID levels, write penalty, erasure coding, tiers, checkpoint, spot instance and the rest |

The lab screenshots are in [`docs/screenshots/`](docs/screenshots/):

| Figure | Screenshot |
| --- | --- |
| 1. Network up, `mdadm` installed, array created, `/proc/mdstat` at 57% resync | [01-array-create-mdstat.jpg](docs/screenshots/01-array-create-mdstat.jpg) |
| 2. ext4 on `/dev/md0`, mounted at `/mnt/raid`, `df -h` showing 3.9 GB | [02-ext4-mount-df.jpg](docs/screenshots/02-ext4-mount-df.jpg) |
| 3. Persistence: the `ARRAY` line in `/etc/mdadm.conf` and `/dev/md0` in `/etc/fstab` | [03-persistence-mdadm-conf-fstab.jpg](docs/screenshots/03-persistence-mdadm-conf-fstab.jpg) |

The rest of this README is the full design: the data tables, the RAID calculations, the architecture, the cost model and the lab demo.

## The case

An AI startup holds five kinds of data, 732 TB in total. Most of the bytes are read once in long streams. The small datasets are the expensive ones, because they are written or updated constantly and cannot be rebuilt cheaply.

**Table 1. Properties of the five datasets**

| Dataset | Size | Skew | Read / write | Mutability | Structure | Lifespan |
| --- | --- | --- | --- | --- | --- | --- |
| Raw data lake | 500 TB | Medium: the newest batches are re-read, old ones almost never | 90 / 10 | Append only, never edited | Unstructured (images, video, text, JSON) | Long: 3 years, then archive |
| Cleaned training sets | 100 TB | High: the current version is read by every job | 95 / 5 | Written once per version | Semi-structured (Parquet, WebDataset) | Medium: replaced every few months |
| Model checkpoints | 50 TB | Low: every recent checkpoint is written, few are read back | 20 / 80 | New file each time, never edited | Unstructured (binary weights) | Short: weeks, keep the last 3 |
| Vector database | 2 TB | High: the hot index is queried all the time | 70 / 30 | Updated in place (inserts and deletes) | Structured (vectors and index) | Long: lives with the product |
| Archived old models | 80 TB | Very low: almost never read | 5 / 95 | Never changes | Unstructured (weights and configs) | Long: 5 years |

Two facts from this table drive most of the design:

- **600 TB of the 732 TB is read in long sequential streams.** Throughput matters more than small random reads.
- **52 TB is the expensive part.** The checkpoints and the search index are written or updated often, and neither can be rebuilt cheaply.

## From data to storage

**Table 2. Access model, protection and tier**

| Dataset | Access model | Why | Protection | Tier |
| --- | --- | --- | --- | --- |
| Raw data lake | Object | Written once in large batches, read as long streams by many GPUs, must grow without a limit | Erasure coding RS(8,3) | Hot, then cold, then archive |
| Cleaned training sets | File (parallel file system) | Every job reads the same version at the same time, so it needs throughput and shared access, not random writes | RAID 6, plus a copy in object storage | Hot, then cold |
| Model checkpoints | Block | A burst of large writes every few minutes, then a read back when a job resumes. Delay matters | RAID 10, plus an asynchronous copy streamed to S3 | Hot |
| Vector database | Managed service | Small, updated in place, queried on every search, so the service must already be replicated and monitored | Replicated by the service, plus daily snapshots to object storage | Hot (managed) |
| Archived old models | Object (archive class) | Never read, kept for reproducibility | Erasure coding RS(8,3) | Archive |

Erasure coding RS(8,3) cuts each object into 8 data pieces and 3 parity pieces, so the overhead is 11 / 8 = 1.375 against 3.0 for three full copies. It suits data that is written once and read in long streams, because repair is the operation that hurts an erasure-coded store, and repairing one lost fragment reads 8 survivors instead of 10.

The write penalty decides the block storage. One small write on RAID 5 costs four disk operations (WP = 4), RAID 6 costs six (WP = 6), and RAID 10 costs two (WP = 2). Checkpoints arrive in bursts of about a terabyte every half hour, so the checkpoint array cannot be RAID 6. The cleaned sets are the opposite: written once per version and read by everyone, so capacity matters more than the write penalty, and RAID 6 survives two failed disks, which matters with 12 TB drives.

## RAID sizing

The sizing uses three relations, with C as usable capacity, U as data disks, d as disk size, n as total disks, R and W as read and write IOPS, and I = 80 IOPS per disk:

```
C = U x d            eta = U / n            n x I >= R + W x WP
```

`n` is the larger of the capacity count and the IOPS count, then rounded by the rule of the RAID level.

**Example 1: model checkpoints, write-bound, RAID 10.** 50 TB, d = 16 TB, peak 4,000 IOPS at 20% read and 80% write, WP = 2.

- R = 800, W = 3,200
- Capacity: U >= 50 / 16 = 3.125, so U = 4 and n = 8
- IOPS: n x 80 >= 800 + 3,200 x 2 = 7,200, so n >= 90
- n = max(8, 90) = 90, rounded up to 92 for an even count
- Check: U = 46, C = 736 TB, eta = 0.50, IOPS = 92 x 80 = 7,360 >= 7,200

Capacity alone asks for 8 disks. The write penalty asks for 92. **The array is write-bound.**

**Table 3. The same checkpoint load on three RAID levels**

| RAID level | WP | R + W x WP | n for IOPS | Final n |
| --- | --- | --- | --- | --- |
| RAID 10 | 2 | 800 + 6,400 = 7,200 | 7,200 / 80 = 90 | 92 (even) |
| RAID 5 | 4 | 800 + 12,800 = 13,600 | 13,600 / 80 = 170 | 170 |
| RAID 6 | 6 | 800 + 19,200 = 20,000 | 20,000 / 80 = 250 | 250 |

**Example 2: cleaned training sets, capacity-bound, RAID 6.** 100 TB, d = 12 TB, peak 600 IOPS after caching at 95% read and 5% write, WP = 6.

- R = 570, W = 30
- Capacity: U >= 100 / 12 = 8.33, so U = 9 and n = 11
- IOPS: n x 80 >= 570 + 30 x 6 = 750, so n >= 9.375, rounded to 10
- n = max(11, 10) = 11
- Check: U = 9, C = 108 TB, eta = 0.82, IOPS = 11 x 80 = 880 >= 750

Here capacity wins, and the two limits sit close together.

Both arrays end up with far more usable space than the dataset needs. That is the price of protection and of the course assumption of 80 IOPS per disk. Real NVMe drives deliver far more IOPS, and the count would fall to the capacity number.

## Architecture

The design is hybrid. Each dataset sits where its access pattern is cheapest.

- **Active checkpoints** stay on the training cluster's own NVMe RAID 10 array, which avoids network latency and egress charges.
- **The index** runs as a managed service, because a small dataset updated in place needs replication and snapshots, not an erasure-coded file system.
- **The lake, the cleaned sets and the archive** go to object storage, which grows without a limit and bills only for what is used.

**Table 4. Where each dataset lives and which service it uses**

| Dataset | Where | AWS service | Service model |
| --- | --- | --- | --- |
| Raw data lake | AWS | Amazon S3 (three classes) with lifecycle rules | PaaS |
| Cleaned training sets | AWS | Amazon FSx for Lustre, linked to S3 | PaaS |
| Model checkpoints | Training cluster, copy in AWS | Local NVMe RAID 10, streamed to S3 while training runs | IaaS and PaaS |
| Vector database | AWS (managed) | Amazon OpenSearch Serverless vector engine, or Aurora PostgreSQL with pgvector | PaaS |
| Archived old models | AWS | Amazon S3 Glacier Deep Archive | PaaS |

One rule holds across the whole design: a running job never reads archive, because an archive restore takes hours and the GPUs would sit idle while they wait.

The most case-specific decision is the checkpoint write path. A failed disk costs nothing on RAID 10, but training runs on spot capacity, and a reclaimed instance takes the local array with it. If the newest durable copy in S3 is hours old, the run restarts from that copy and every GPU repeats the work. So the design streams each checkpoint to S3 in the background as soon as it is written. Training never waits for the upload, and the durable copy is never more than five minutes behind.

What that saves: a fleet of 64 GPUs writes a checkpoint every 30 minutes, and a spot reclaim lands about once every three days, so roughly four times in a 14-day run. Without streaming the newest durable copy is the end-of-epoch upload, up to two hours old, so one reclamation throws away 128 GPU-hours. With streaming the loss is 5.3 GPU-hours. That is 122.7 GPU-hours saved per reclamation, about 491 over four of them, or 7.7 hours of the whole fleet's time. At an assumed $1.50 per GPU-hour it is about $737 per run and about $4,400 a year at six runs. The streaming adds no storage cost, because those checkpoints are already counted below, the copy stays in the same region, and the extra writes fit inside the 4,000 IOPS peak the array is already sized for.

## Cost

Monthly cost = raw TB x price per TB, and raw TB = logical TB x overhead: 2.0 for mirroring, 11 / 9 = 1.222 for the RAID 6 file array, 11 / 8 = 1.375 for erasure coding. Course prices are $20 for hot block, $12 for file, $6 for object and $2.50 for cold object, per TB per month.

**Table 5. Monthly cost of the tier-matched design**

| Dataset (storage class) | Logical TB | Overhead | Raw TB | $/TB | Training month | Idle month |
| --- | --- | --- | --- | --- | --- | --- |
| Vector index (managed, hot block) | 2 | 1.375 | 2.75 | 20 | 55.00 | 6.88 |
| Checkpoints, active (hot block) | 20 | 2.0 | 40.00 | 20 | 800.00 | 0.00 |
| Checkpoints, older (cold object) | 30 | 1.375 | 41.25 | 2.50 | 103.13 | 103.13 |
| Cleaned sets (file, RAID 6) | 100 | 1.222 | 122.22 | 12 | 1,466.67 | 1,466.67 |
| Raw lake, newest (object) | 150 | 1.375 | 206.25 | 6 | 1,237.50 | 1,237.50 |
| Raw lake, older (cold object) | 350 | 1.375 | 481.25 | 2.50 | 1,203.13 | 1,203.13 |
| Archived models (archive) | 80 | 1.375 | 110.00 | 2.50 | 275.00 | 275.00 |
| **Total** | **732** | | **1,003.72** | | **5,140.43** | **4,292.31** |

**Table 6. Monthly cost of the baseline, everything on hot block storage**

| Dataset | Logical TB | Raw TB (x 2.0) | $/TB/month | Monthly cost |
| --- | --- | --- | --- | --- |
| Raw data lake | 500 | 1,000.0 | 20 | 20,000.00 |
| Cleaned training sets | 100 | 200.0 | 20 | 4,000.00 |
| Model checkpoints | 50 | 100.0 | 20 | 2,000.00 |
| Vector database | 2 | 4.0 | 20 | 80.00 |
| Archived old models | 80 | 160.0 | 20 | 3,200.00 |
| **Total** | **732** | **1,464.0** | | **29,280.00** |

The saving against the baseline:

- Training month: $29,280.00 - $5,140.43 = $24,139.57 less, **82.4% cheaper**.
- Idle month: $29,280.00 - $4,292.31 = $24,987.69 less, **85.3% cheaper**.
- The year, one training month plus eleven idle months: $5,140.43 + 11 x $4,292.31 = $52,355.84, against $351,360.00. The saving is $299,004.16, or **85.1%**.

Most of the saving comes from the 350 TB of lake data and the 80 TB of archived models that would otherwise sit on hot block storage. Compute is left out on purpose: the GPUs are spot instances billed only while a job runs, so an idle month carries no GPU cost at all.

Backups are only taken where data cannot be rebuilt. The raw lake can be ingested again, but the checkpoints and the index cannot, so those 52 TB go to S3 in another region with Object Lock, at 52 x 1.375 x $2.50 = $178.75 per month. With the same protection the baseline becomes $31,360.00, against $5,319.18 in a training month and $4,471.06 in an idle month, and the saving stays between 83.0% and 85.7%.

## Risks and lifecycle

The report lists the anti-patterns this design avoids. The short version:

- **All training data behind one file server.** One controller throttles every GPU. The design uses a parallel file system for the cleaned sets and parallel object reads for the lake.
- **Checkpoints on object storage.** Erasure coding is slow for small updates. Active checkpoints stay on a RAID 10 block array, and object storage holds only the older copies.
- **Everything on hot block storage.** Lifecycle rules move data to cold and archive, which is where the 82% to 85% saving comes from.
- **Backups taken only at the end of an epoch.** One spot reclamation throws away up to two hours of a 64-GPU run. Streaming keeps the durable copy five minutes old.
- **A self-hosted index on one machine.** A rebuild takes hours and search is down meanwhile. A managed service makes it a restore.
- **Archive storage for data a job needs.** Only data with no running job goes to archive.
- **A backup on the same array, or replication used as a backup.** Copies go to S3 in another region with Object Lock, versioned and immutable.

Lifecycle rules:

| Dataset | Rule |
| --- | --- |
| Lake | Hot for 30 days, cold after 90 days without a read, archive after 2 years |
| Cleaned sets | Hot while it is the current version, cold when replaced, deleted after a year |
| Checkpoints | Last three per run stay hot, older ones cold after 30 days, deleted after six months |
| Index | Daily snapshots to object storage |
| Archived models | Five years in archive |

Other risks: egress, which is why training runs in the same region as the data; lock-in, which is limited because the lake is stored in open formats and the index can be rebuilt; price changes, which are a rule change rather than a code change; and restore time, which is why no running job reads archive.

## Appendix: the lab demo

To check that RAID 10 behaves as the sizing assumes, a small array was built with `mdadm` on Alpine Linux 3.25.1 (live, x86_64) in VirtualBox, with mdadm 4.6 and e2fsprogs 1.47.4 from the Alpine v3.25 main repository.

| Parameter | Value |
| --- | --- |
| Array | `/dev/md0`, RAID 10, near=2, 512K chunk, write-intent bitmap |
| Members | 4 virtual disks of 2 GB: `/dev/sda`, `/dev/sdb`, `/dev/sdd`, `/dev/sde` (an 8 GB `/dev/sdc` left untouched) |
| Size and state | 4,188,160 KiB (3.99 GiB) usable, 4 of 4 devices active, 0 failed |
| Filesystem | ext4 on `/dev/md0`: 1,047,040 blocks, 262,144 inodes, mounted at `/mnt/raid` after `modprobe ext4` |
| Test | `/mnt/raid/test.txt` written and read back |
| Persistence | ARRAY line in `/etc/mdadm.conf`, `/dev/md0` in `/etc/fstab` |

The lab is a proof of concept: it shows the level, the mirroring and the mount. It does not replace the sizing above, which is what decides the real counts (92 disks for the checkpoints, 11 for the cleaned sets). Screenshots of the array, the filesystem and the persistence are in Appendix A of the report and in [`docs/screenshots/`](docs/screenshots/); the commands and their output are written out in [docs/lab-setup.md](docs/lab-setup.md).

## Notes on the numbers

The case gives only the sizes. The other five properties of each dataset, the peak IOPS, the disk sizes, the tier splits and the GPU-hour rate are assumptions, and Section 8 of the report lists all of them. The arithmetic is checked step by step so that every figure can be recomputed from the tables.

## License

MIT, see `LICENSE`. The report and the slides were written for AIE431 Cloud Storage Infrastructure, December 2026.
