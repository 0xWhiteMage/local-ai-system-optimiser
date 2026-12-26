# Wave: entry 4694 (2026-12-26)

## 4694. cuda graph deployment trades memory for launch savings with per-shape graphs multiplying memory pressure while on-demand capture spikes p99 to 62ms and padding wastes 31 percent of token work — measurement — https://arxiv.org/abs/2610.23861

- Grade: B+ (controlled measurement, H800)
- Bucket: gpu. The cuda graph cost structure: launch elimination is not free because graph-per-shape memory and capture misses reintroduce tails making graph strategy shape-dependent — p99 3x on miss. padding 31 percent. engine-owned tradeoff.
