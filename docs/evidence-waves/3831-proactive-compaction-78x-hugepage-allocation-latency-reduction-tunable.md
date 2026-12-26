# Wave: entry 3831 (2026-12-26)

## 3831. proactive compaction reduces hugepage allocation p95 latency 78x from 33.8ms to 429 microseconds in fragmented memory: the compaction proactiveness sysctl makes prevention cheap — measurement — https://lwn.net/Articles/817905/

- Grade: A- (kernel upstream measurement)
- Bucket: linux-memory. Positive compaction evidence with a mechanism: background compaction during idle time prevents the synchronous compaction stall — the cost moves off the allocation path. But the benefit only matters for hugepage-dependent workloads and compaction cost is content-dependent per entry 3814. Fragmentation prevention is tunable but workload-shaped.
