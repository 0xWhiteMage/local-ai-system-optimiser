# Wave: entry 1250 (2026-12-24)

## 1250. cuda graphs batch-1 decode speedup 1.26x measured across 10 fresh sessions with bootstrap confidence — the launch tax is real on h100 but not l4 — 44-cell cross-gpu study — https://arxiv.org/html/2605.30571
- Grade: A (within-session A/B across 10 fresh containers, 10000-resample bootstrap CI)
- Bucket: cuda-graphs. Rigorous launch-tax measurement: CUDA graphs cut H100 batch-1 decode step time from 14.8 to 11.8ms — a consistent 1.26x across all sessions — while L4 shows no benefit because HBM bandwidth dominates there. The launch-tax/memory-floor balance is platform-dependent: the same optimization is essential on one GPU and useless on another.
