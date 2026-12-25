# Wave: entry 2535 (2026-12-25)

## 2535. linux perf event counting non deterministic across machines: same microbenchmark yields divergent counts — root cause in processor pmu design — systematic study — https://hdl.handle.net/10012/10184
- Grade: B+ (systematic study)
- Bucket: measurement-methodology. Hardware counters themselves are non-deterministic: rerun-to-rerun variation in counting mode on identical workloads. Performance counter measurements carry hardware-level noise — single counter readings cannot ground conclusions. Validates repetition-and-distribution methodology for anything involving hardware counters.
