# Wave: entry 4550 (2026-12-26)

## 4550. attention becomes the dominant execution component exceeding feed-forward computation at batch sizes greater than 64 making it the primary source of the throughput plateau — measurement — https://arxiv.org/abs/2607.29575

- Grade: B+ (controlled measurement)
- Bucket: serving. The attention dominance exact: throughput plateau is attention-bandwidth-limited not weight-bandwidth making scaling capacity attention-limited — attention dominates at batch 64. Plateau is attention. Not weights.
