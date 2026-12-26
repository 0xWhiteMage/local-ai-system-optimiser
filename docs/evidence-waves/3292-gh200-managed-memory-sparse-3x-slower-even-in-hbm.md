# Wave: entry 3292 (2026-12-26)

## 3292. cuda managed memory costs 2.6-3x slowdown for sparse access patterns even when everything fits in hbm: the heaviest in-hbm tax falls on the workload that spills most gracefully — measurement — https://dl.acm.org/doi/10.1145/3816891.3834901

- Grade: A- (peer-reviewed measurement)
- Bucket: gpu-memory. The managed-memory inversion documented: access pattern determines both the tax and the spill behavior inversely — dense convolution pays nothing but collapses at the limit while sparse lookups pay 3x always but degrade gracefully. Unified memory decisions are access-pattern decisions. Approaching the hbm limit costs 3.85x throughput and crossing it 11.5x — oom conversion into slowness is not free capacity.
