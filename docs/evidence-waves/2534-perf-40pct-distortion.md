# Wave: entry 2534 (2026-12-25)

## 2534. perf profiling inflates workload runtime 40 percent and underreports cycles 76 percent: standard tool both perturbs and mismeasures — validated against clock — sigmod measurement — https://db.cs.cmu.edu/papers/2024/kakaraparthy-sigmodrec2024.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: measurement-methodology. The observer-effect quantification for linux's standard profiler: perf measurements are wrong in both directions — the tool costs 40 percent runtime and misses three quarters of cycles. Analysis built on perf data is distorted at source. Papi and pmu-metrics measure accurately — tool selection determines measurement validity. Supports the measurement-tooling-skepticism evidence with quantified magnitude.
