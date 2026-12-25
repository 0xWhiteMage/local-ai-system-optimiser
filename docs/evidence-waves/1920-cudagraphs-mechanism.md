# Wave: entry 1920 (2026-12-25)

## 1920. cuda graphs help exactly when launch tax dominates: 1.25x speedup on h100 batch-1 decode but statistically null on l4 where bandwidth dominates — the mechanism test decides applicability — 44-cell cross-gpu study — https://arxiv.org/html/2605.30571
- Grade: A (controlled mechanism test, bootstrap cis, cross-gpu)
- Bucket: cuda-runtime. Why cuda-graphs advice conflicts across sources: the benefit is real only where per-kernel launch overhead is the bottleneck — compute-rich h100 yes, bandwidth-bound l4 no. Whether graphs help is a hardware-class question answerable by the bandwidth ceiling, not a universal win. Batch-1 decode on bandwidth-saturated hardware gains nothing. Explains the earlier 25-percent-negative result: graphs applied where bandwidth dominates cost capture overhead for zero benefit.
