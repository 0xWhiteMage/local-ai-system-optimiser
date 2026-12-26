# Wave: entry 4396 (2026-12-26)

## 4396. minor page fault handling takes 1.27 microseconds average 3.20 tail in unmodified linux kernel at 2552-6432 cpu cycles per fault: fault handling is pure kernel overhead — measurement — https://dl.acm.org/doi/full/10.1145/3547142

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The fault cost quantified: thousands of cpu cycles per minor fault making memory management a direct tax on every page touch — faults cost microseconds. Kernel overhead exact. Per-page tax real.
