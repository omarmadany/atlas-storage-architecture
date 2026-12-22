# Risks, anti-patterns and lifecycle

The design is only as good as the failure modes it refuses. This document lists the
anti-patterns the report names, what each one costs, how this design avoids it, and the
lifecycle rules that keep 732 TB from sitting on expensive storage.

## Anti-patterns and how the design avoids them

| Anti-pattern | Why it is a problem | How this design avoids it |
| --- | --- | --- |
| All training data behind one file server | One controller limits the throughput, so every GPU waits for data | Parallel file system for the cleaned sets, object storage read in parallel for the lake |
| Checkpoints on object storage | Erasure coding is slow for small updates and adds delay to every write | RAID 10 block array for the active checkpoints; object storage only for the older copies |
| Everything on hot block storage | Paying $20 per TB for 500 TB of cold lake data | Lifecycle rules move data to cold and archive; the monthly cost falls by 82% to 85% |
| Checkpoints copied to S3 only at the end of an epoch | A spot reclamation loses up to two hours of a 64-GPU run, about 128 GPU-hours each time | Checkpoints stream to S3 as they are written, so the durable copy is never more than five minutes old |
| A self-hosted vector index on one machine | The index is updated in place, so a rebuild takes hours and search is down meanwhile | A managed vector service keeps its own copies and snapshots; the rebuild is a restore |
| Archive storage for data a job needs | A restore takes hours, so the GPUs stay idle | Only data with no running job goes to archive; the lake stays hot for 30 days |
| Backup on the same array | One controller failure or one bad delete destroys both copies | Copies go to S3 in another region with Object Lock |
| Replication used as a backup | A bad delete or a corrupted file replicates immediately | The backup is a versioned, immutable copy, not a live replica |
| Keeping every checkpoint forever on hot storage | 50 TB grows every week and the array fills up | Keep the last 3 checkpoints per run, move older ones to cold after 30 days |

The two that are specific to this case:

**The write path is the risk that costs money, not the disk.** RAID 10 already survives a
failed disk. But training runs on spot capacity, and when a spot instance is reclaimed the
local array goes with it. If the newest durable copy in S3 is hours old, the run restarts
from that copy and every GPU repeats the work. Streaming each checkpoint to S3 in the
background keeps the durable copy within five minutes, and training never waits for the
upload. For a 64-GPU fleet that is 128 GPU-hours lost per reclamation without streaming
against 5.3 with it: 122.7 GPU-hours saved each time, about 491 over the four reclamations
of a 14-day run, 7.7 hours of the whole fleet's time, about $737 per run at $1.50 per
GPU-hour and about $4,400 a year at six runs. The streaming adds no storage cost, because
those checkpoints are already counted in the cost model, the copy stays in the same region,
and the extra writes fit inside the 4,000 IOPS peak the array is already sized for.

**Protecting the checkpoints on disk but not off the machine protects the wrong thing.**
That is the whole argument for the streaming copy. The same logic decides what gets backed
up at all: the raw lake can be re-ingested, the checkpoints and the index cannot, so only
those 52 TB are copied cross-region.

## Lifecycle rules

| Dataset | Rule |
| --- | --- |
| Lake | Hot for 30 days, cold after 90 days without a read, archive after 2 years |
| Cleaned sets | Hot while it is the current version, cold when a new version replaces it, deleted after a year |
| Checkpoints | The last three per run stay hot, older ones go cold after 30 days and are deleted after six months. The S3 stream is versioned, so the copy survives the local delete |
| Index | The managed service snapshots the index daily to object storage, so a lost index is a restore, not a rebuild |
| Archived models | Five years in archive |

Two constraints hold these rules in place. A running job never reads archive, because a
restore takes hours. And the lake's hot window (30 days) is deliberately shorter than its
cold trigger (90 days without a read), so a batch that is still being re-read stays hot
until the reads stop.

## Other risks

- **Egress.** Reading 500 TB out of AWS would cost more than the storage itself, so training
  runs in the same region as the data. This is also why the active checkpoints stay on the
  cluster's own array instead of in the cloud.
- **Lock-in.** The lake is stored in open formats (Parquet, WebDataset) and the index can be
  rebuilt from the cleaned sets, so the data can move to another vendor. The four-vendor
  service table in the report exists for the same reason: the design maps onto Azure, Google
  Cloud and Huawei Cloud without changing the shape of it.
- **Price changes.** Lifecycle rules are declarative, so a new storage class is a rule
  change, not a code change.
- **Restore time.** Archive restores take hours, so no running job reads archive data. This
  is a design constraint, not an operational hope.
- **The size assumptions.** The tier splits (20 TB hot / 30 TB cold for checkpoints,
  150 TB / 350 TB for the lake) and the peak IOPS are estimates. If the real write burst is
  larger than 4,000 IOPS, the checkpoint array grows with it, because that array is
  write-bound: the disk count follows the write penalty directly.
