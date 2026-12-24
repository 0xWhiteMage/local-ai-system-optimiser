# Wave: entry 1571 (2026-12-24)

## 1571. mglru improves average performance under memory pressure but execution-time variance persists at 2-3x between runs — page replacement characterization — https://aojsd.github.io/assets/papers/IISWC_2024_MGLRU.pdf
- Grade: A (peer-reviewed systematic characterization, 25 executions per config)
- Bucket: memory-management. MGLRU's honest verdict: better eviction decisions improve average performance and reduce swapping — but performance VARIANCE across identical runs persists at 2-3x. Memory-pressure execution is inherently stochastic: better policies shift the mean without taming the distribution. Benchmarking memory-pressured workloads needs many repetitions because single-run comparisons are noise.
