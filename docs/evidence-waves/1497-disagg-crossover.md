# Wave: entry 1497 (2026-12-24)

## 1497. disaggregation crossover is hit-rate-determined: cache-aware disaggregated serving pays off when the hit rate exceeds transfer-overhead ratio — analytical model validated — https://doi.org/10.51483/ijaiml.2970
- Grade: A- (validated analytical model, 189 measured scenarios)
- Bucket: serving-economics. Whether disaggregated serving helps is computable: the crossover is when hit-rate times compute-saved exceeds transfer overhead. At CPU-scale compute the condition is never binding (transfer always wins); at GPU-scale it's marginal and architecture-dependent. Disaggregation is not an architecture to adopt or reject — it's an operating-point calculation.
