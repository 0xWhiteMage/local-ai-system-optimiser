# Wave: entry 9376 (2026-12-26)

## 9376. Remote KV tier measured inversion: enabling a shared remote cache left median TTFT unchanged but raised 16k-token p99 from 3.96s to 17.3s — a remote hit took 0.88s against 0.31s to recompute, synchronous loading turned a hit-heavy stream into an unstable queue at 7% GPU busy, and hits on prompts shorter than ~17k tokens cannot beat recompute at ANY bandwidth because of fixed per-hit engine cost. https://arxiv.org/abs/2610.21500

- Grade: A
- Bucket: memory-hierarchy
