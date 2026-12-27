# Wave: entry 9390 (2026-12-26)

## 9390. Edge capacity doctrine measured: consumer GPUs cap at 4-16GB while a 27B model in 4-bit needs 17-25GB, so both test GPUs were out-of-memory before the first step while system RAM held the model at 37-60% utilization — the edge binding constraint is memory capacity not compute; CPU-only inference runs at overnight-batch speed (0.6-2.4 tok/s for 27B), viable only for batch-tolerant workloads. https://arxiv.org/abs/2610.17551

- Grade: A-
- Bucket: memory-hierarchy
