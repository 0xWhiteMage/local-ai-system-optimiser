# Wave: entry 3794 (2026-12-26)

## 3794. disaggregated serving coordination cost is paid on every request whether cache hits or not: routing lookup plus worker selection adds sub-millisecond but universal latency — measurement — https://doi.org/10.51483/ijaiml.2970

- Grade: B+ (controlled measurement)
- Bucket: serving. The coordination tax quantified: disaggregation architectures pay routing overhead on every request independent of benefit — the crossover point depends on hit rate because hits amortize the coordination cost while misses pay it pure. Cache-aware routing pays for itself only above a workload-dependent hit rate. Architecture choices embed hidden fixed costs.
