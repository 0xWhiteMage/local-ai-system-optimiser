# Wave: entry 3569 (2026-12-26)

## 3569. increasing batch size raises gpu communication volume creating parallelization inefficiency while memory use grows more aggressive until a threshold where oom emerges: batch scaling interacts with parallelism nonlinearly — measurement — https://doi.org/10.7840/kics.2024.49.10.1377

- Grade: B- (controlled measurement)
- Bucket: inference-physics. The batch-parallelism interaction documented: communication overhead grows with batch under tensor parallelism eroding both optimizations simultaneously — the configuration space is jointly constrained not independently tunable. Memory exhaustion arrives suddenly at a threshold rather than gradually. Batch sizing cannot be separated from parallelism decisions.
