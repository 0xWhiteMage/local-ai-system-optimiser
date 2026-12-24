# Wave: entry 1595 (2026-12-24)

## 1595. latency-inducing unsuccessful migration: the kernel migrates pages pointlessly trying to form hugepages, and the cost grows with fragmentation until it dominates the benefit — asplos measurement — https://doi.org/10.1145/3296957.3173203
- Grade: A (peer-reviewed ASPLOS)
- Bucket: memory-management. The hugepage vicious cycle has a mechanism: pollution fragmentation scatters unmovable pages, then the kernel performs latency-inducing unsuccessful migrations trying to assemble contiguous hugepages — wasted work growing with fragmentation. Hugepage cost is a function of system age and fragmentation state: the same setting measures differently on a fresh boot versus a week-old server. Benchmark comparisons that ignore uptime are confounded.
