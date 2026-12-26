# Wave: entry 3275 (2026-12-26)

## 3275. meta fleet measurement: memory fragmentation happens within the first hour of running workloads and shows zero correlation with uptime thereafter — 23 percent of servers cannot allocate even one 2mb contiguous block — measurement — https://doi.org/10.1145/3579371.3589079

- Grade: A (production fleet measurement)
- Bucket: linux-memory. The fragmentation-timescale correction: aging is not gradual — systems fragment almost immediately and stay that way. Fresh-boot benchmarks are measuring a state that exists only in the first hour. Longevity testing cannot help because fragmentation is not progressive: it is immediate and persistent. Hugepage allocation claims require testing on fragmented systems.
