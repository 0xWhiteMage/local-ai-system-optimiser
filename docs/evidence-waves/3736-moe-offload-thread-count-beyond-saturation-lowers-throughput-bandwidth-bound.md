# Wave: entry 3736 (2026-12-26)

## 3736. moe cpu offload saturates memory bandwidth at only 8 threads of 12 with additional cores lowering throughput while driving utilization to 100 percent: more parallelism hurts once bandwidth-bound — measurement — https://doi.org/10.1109/icitce70363.2026.11741414

- Grade: B+ (controlled measurement)
- Bucket: inference-physics. The parallelism-inversion documented: memory-bandwidth-bound decode cannot use additional threads so extra cores add contention without bandwidth — cpu utilization at 100 percent is a symptom not a cause. Quantizations collapse into a narrow decode band because bandwidth not arithmetic governs. Core count tuning is bandwidth-constrained.
