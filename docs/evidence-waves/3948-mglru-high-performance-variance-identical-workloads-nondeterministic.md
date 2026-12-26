# Wave: entry 3948 (2026-12-26)

## 3948. mglru exhibits high performance variation across otherwise identical workload executions and simple parameter adjustments are not a panacea: memory management outcomes are nondeterministic — measurement — https://aojsd.github.io/assets/papers/IISWC_2024_MGLRU.pdf

- Grade: A- (iiswc measurement)
- Bucket: linux-memory. The mglru variability documented: the modern kernel memory manager produces different results on repeat runs of identical workloads — memory management behavior is state-and-timing-dependent making static evaluation misleading. Kernel memory outcomes are stochastic. Tuning evaluation requires repeated measurement.
