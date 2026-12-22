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
