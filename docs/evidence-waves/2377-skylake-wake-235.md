# Wave: entry 2377 (2026-12-25)

## 2377. skylake wake-up latency baseline 235 microseconds versus 3 for haswell: microarchitectural regression in idle transition cost — measured — https://doi.org/10.1145/3632366.3632385
- Grade: A- (controlled measurement)
- Bucket: power. The idle-wake cost is generation-dependent with a regression: newer isn't better — skylake's wake baseline is 78x worse than haswell's. The idle-latency tax for bursty inference preprocessing is hardware-generation-variable. Explains part of cross-system variance in bursty workload performance: wake costs are not uniform across cpu generations.
