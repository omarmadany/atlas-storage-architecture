# Cost model

This document turns the architecture into a monthly bill: raw terabytes from logical
terabytes and protection overhead, priced by storage class, for a training month and an
idle month, against a baseline that puts everything on hot block storage.

Every figure is the one in the report. The arithmetic is shown so it can be recomputed.

## 1. Method, overheads and prices

```
monthly cost = raw TB x price per TB per month
raw TB       = logical TB x overhead
```

The three overheads used:

| Protection | Overhead | Where it applies |
| --- | --- | --- |
| Mirroring (RAID 10) | 2.0 | active checkpoints, and the all-hot baseline |
| RAID 6 on 11 disks | `11 / 9 = 1.222` | cleaned training sets on the file array |
| Erasure coding RS(8,3) | `11 / 8 = 1.375` | lake, archive, older checkpoints, vector index |

Course prices, per TB per month: **$20** hot block, **$12** file, **$6** object, **$2.50**
cold object.

RS(8,3) means each object is cut into 8 data pieces and 3 parity pieces, so 11 pieces are
stored for 8 pieces of data: `11 / 8 = 1.375`. That is against 3.0 for three full copies and
1.4 for RS(10,4).

### Tiers

| Tier | Meaning | Storage class and price | Our datasets |
| --- | --- | --- | --- |
| Hot | used all the time and must be fast | hot block $20, or standard object $6 | checkpoints, vector database, current cleaned sets, newest lake batches |
| Warm | used often, but speed is less important | file $12, or standard object $6 | cleaned sets being replaced, lake data 30 to 90 days old |
| Cold | rarely used, but still opens at once | cold object $2.50 | lake data older than 90 days, superseded checkpoints |
| Archive | kept for the rules and almost never read; a restore takes hours | cold object $2.50 (real archive classes are cheaper) | archived models, lake data older than 2 years |

Two notes on the prices. Cold object and archive are both $2.50 because the course price
list has no separate archive price. And one rule follows from the table: data that a
running job reads must sit on hot or warm storage, never archive, because an archive
restore takes hours and the GPUs would sit idle while they wait.

## 2. The tier-matched design

The case asks for two different months:

- **Training month**: the active checkpoints sit on hot block storage and the index is live.
- **Idle month**: no job runs, the 20 TB of active checkpoints drain to cold object storage,
  and the managed index keeps only its snapshot.

| Dataset (storage class) | Logical TB | Overhead | Raw TB | $/TB | Training $ | Idle $ |
| --- | --- | --- | --- | --- | --- | --- |
| Vector index (managed, hot block) | 2 | 1.375 | 2.75 | 20 | 55.00 | 6.88 |
| Checkpoints, active (hot block) | 20 | 2.0 | 40.00 | 20 | 800.00 | 0.00 |
| Checkpoints, older (cold object) | 30 | 1.375 | 41.25 | 2.50 | 103.13 | 103.13 |
| Cleaned sets (file, RAID 6) | 100 | 1.222 | 122.22 | 12 | 1,466.67 | 1,466.67 |
| Raw lake, newest (object) | 150 | 1.375 | 206.25 | 6 | 1,237.50 | 1,237.50 |
| Raw lake, older (cold object) | 350 | 1.375 | 481.25 | 2.50 | 1,203.13 | 1,203.13 |
| Archived models (archive) | 80 | 1.375 | 110.00 | 2.50 | 275.00 | 275.00 |
| **Total** | **732** | - | **1,003.72** | - | **5,140.43** | **4,292.31** |

How the rows add up:

- Vector index: `2 x 1.375 = 2.75` raw TB. In a training month it is live hot block at
  `2.75 x 20 = 55.00`; idle it keeps only its snapshot at `2.75 x 2.50 = 6.88`.
- Active checkpoints: 20 TB of the 50 TB stay hot, mirrored: `20 x 2.0 = 40` raw TB at
  `40 x 20 = 800.00`. Idle, nothing is active, so `0.00`.
- Older checkpoints: the other 30 TB move to cold object: `30 x 1.375 = 41.25` at
  `41.25 x 2.50 = 103.13`. Same in both months.
- Cleaned sets: `100 x 1.222 = 122.22` raw TB on file storage at `122.22 x 12 = 1,466.67`.
- Lake, newest: 150 TB in standard object, `150 x 1.375 = 206.25` at `206.25 x 6 = 1,237.50`.
- Lake, older: 350 TB in cold object, `350 x 1.375 = 481.25` at `481.25 x 2.50 = 1,203.13`.
- Archived models: `80 x 1.375 = 110.00` at `110 x 2.50 = 275.00`.

The lake, the cleaned sets and the archive cost the same in both months. That is the point
of the design: they are storage, not compute.

## 3. The baseline and the saving

The baseline is the naive answer: everything on hot block storage with mirroring,
`2.0` overhead at `$20` per TB per month.

| Dataset | Logical TB | Raw TB (x 2.0) | $/TB/month | Monthly cost |
| --- | --- | --- | --- | --- |
| Raw data lake | 500 | 1,000.0 | 20 | 20,000.00 |
| Cleaned training sets | 100 | 200.0 | 20 | 4,000.00 |
| Model checkpoints | 50 | 100.0 | 20 | 2,000.00 |
| Vector database | 2 | 4.0 | 20 | 80.00 |
| Archived old models | 80 | 160.0 | 20 | 3,200.00 |
| **Total** | **732** | **1,464.0** | - | **29,280.00** |

The saving:

| Comparison | Arithmetic | Result |
| --- | --- | --- |
| Training month | `29,280.00 - 5,140.43` | **$24,139.57 less, 82.4% cheaper** |
| Idle month | `29,280.00 - 4,292.31` | **$24,987.69 less, 85.3% cheaper** |
| The year (1 training + 11 idle months) | `5,140.43 + 11 x 4,292.31 = 52,355.84` against `12 x 29,280.00 = 351,360.00` | **$299,004.16 less, 85.1%** |

Most of the saving comes from the 350 TB of lake data and the 80 TB of archived models that
would otherwise sit on hot block storage: those two rows alone are 23,200.00 of the 29,280.00
baseline.

Compute is deliberately not in the table. The GPUs are spot instances billed only while a
job runs, so an idle month carries no GPU cost at all. The one place a GPU-hour rate appears
is the checkpoint-streaming argument ($1.50 per GPU-hour, about $4,400 a year), and it is
kept out of the storage comparison.

### Backups

Only the data that cannot be rebuilt is copied off the primary system. The raw lake can be
ingested again; the checkpoints and the index cannot. So the 52 TB of checkpoints and index
go to S3 in another region under Object Lock:

```
52 x 1.375 x $2.50 = $178.75 per month
```

With the same protection applied to the baseline (52 TB at `2.0 x $20`), the comparison
becomes:

| | Protected design | Protected baseline |
| --- | --- | --- |
| Training month | 5,140.43 + 178.75 = **$5,319.18** | **$31,360.00** |
| Idle month | 4,292.31 + 178.75 = **$4,471.06** | **$31,360.00** |
| Saving | 83.0% to 85.7% | - |

The saving survives the extra copy: between 83.0% and 85.7% depending on the month.
