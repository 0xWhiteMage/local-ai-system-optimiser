# Wave: entry 2016 (2026-12-25)

## 2016. nccl communication has three operating regions: fixed latency dominates small batches making tp actively harmful at low concurrency — kernel-level breakdown — https://arxiv.org/html/2610.05305
- Grade: A- (controlled kernel-level profiling)
- Bucket: parallelism. The mechanism behind tp's small-batch penalty quantified: the fixed communication latency term dominates when per-token work is small, so tensor parallelism inverts from help to harm at exactly the batch sizes single-user inference runs at. Matches the gb10 cluster evidence where tp2 halves decode latency only because the interconnect is fast enough to shrink the fixed term. Interconnect quality decides whether tp helps at all.
