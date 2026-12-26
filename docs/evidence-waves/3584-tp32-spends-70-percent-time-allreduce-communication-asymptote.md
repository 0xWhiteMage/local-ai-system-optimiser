# Wave: entry 3584 (2026-12-26)

## 3584. at 32 gpus tensor parallelism spends over 70 percent of gpu time in all-reduce communication: scaling terminates in communication saturation not memory or compute — measurement — https://arxiv.org/abs/2612.17570

- Grade: B+ (controlled measurement)
- Bucket: distributed. The tp scaling ceiling quantified: communication share grows with parallelism degree until it dominates everything — the practical tp limit is set by the interconnect not the model. Data parallelism scales better beyond 8 gpus for prefill-heavy work. Parallelism strategy must shift with scale.
