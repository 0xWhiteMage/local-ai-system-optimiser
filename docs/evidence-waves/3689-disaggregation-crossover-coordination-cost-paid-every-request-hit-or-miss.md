# Wave: entry 3689 (2026-12-26)

## 3689. cache-aware disaggregation pays a coordination cost on every request whether or not it hits the cache: the crossover where disaggregation wins depends on hit rate transfer size and network not on architecture alone — measurement — https://doi.org/10.51483/ijaiml.2970

- Grade: B+ (controlled measurement)
- Bucket: serving. The disaggregation crossover model validated with real measurements: the architecture is not universally beneficial because fixed coordination costs amortize only over cache hits — benefit is workload-hit-rate-dependent. Routing adds milliseconds per request. Disaggregation is a workload-conditional optimization not a serving default.
