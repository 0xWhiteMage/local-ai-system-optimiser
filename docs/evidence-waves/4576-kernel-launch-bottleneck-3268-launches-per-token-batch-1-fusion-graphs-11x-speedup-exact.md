# Wave: entry 4576 (2026-12-26)

## 4576. small-batch inference is bottlenecked by 3268 kernel launches per token not computation with operator fusion plus cuda graph capture achieving 11.26x speedup at batch-1 — measurement — https://doi.org/10.1109/aicas69579.2026.11761609

- Grade: B+ (controlled measurement, IEEE)
- Bucket: serving. The kernel-launch bottleneck exact: thousands of launches per token make batch-1 decode a host-dispatch problem with fusion and graphs recovering an order of magnitude — 3268 launches per token. 11x from fusion. Host-bound.
