# Wave: entry 1676 (2026-12-24)

## 1676. moe pinning has a measured crossover: pinned experts lose single-stream speed but hold throughput to 16 concurrent users while unpinned collapses at 12 — apple silicon crossover study — https://doi.org/10.5281/zenodo.23182002
- Grade: B+ (systematic measurement)
- Bucket: serving-memory. Expert pinning trades single-stream performance for concurrency resilience — the win appears only above a concurrency threshold, and mild routing skew caps it. Yet another operating-point function: the right MoE memory policy depends on serving concurrency, validating the measurement-before-configuration pipeline at the engine level too.
