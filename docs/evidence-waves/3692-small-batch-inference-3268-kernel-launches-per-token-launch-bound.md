# Wave: entry 3692 (2026-12-26)

## 3692. batch-1 inference issues 3268 kernel launches per token with elementwise kernels dominating count but contributing minimal compute: fusion plus cuda graphs yields 11.26x speedup — measurement — https://doi.org/10.1109/aicas69579.2026.11761609

- Grade: B+ (controlled measurement)
- Bucket: inference-physics. The launch-overhead magnitude quantified: thousands of launches per token means decode is a cpu-dispatch problem as much as a memory problem — the gpu waits for the host. Graph capture converts dispatch cost into one-time capture. Explains why batch-1 decode underperforms bandwidth analysis.
