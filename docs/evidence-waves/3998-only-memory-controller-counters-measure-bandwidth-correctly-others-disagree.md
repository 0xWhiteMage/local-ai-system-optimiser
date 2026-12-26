# Wave: entry 3998 (2026-12-26)

## 3998. cpu performance counters for memory bandwidth disagree with each other: only counters inside the memory controller measure correctly making naive bandwidth measurement systematically wrong — measurement — https://dl.acm.org/doi/10.1145/3368474.3368476

- Grade: A- (peer-reviewed measurement)
- Bucket: measurement. The bandwidth-counter chaos documented: seemingly equivalent counters produce different results because they measure different paths — memory observability requires knowing exactly which counter answers which question. Hardware telemetry is semantics-dependent. Bandwidth measurement is counter-specific.
