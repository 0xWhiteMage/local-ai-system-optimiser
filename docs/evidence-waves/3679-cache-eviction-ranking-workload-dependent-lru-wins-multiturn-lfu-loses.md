# Wave: entry 3679 (2026-12-26)

## 3679. lru approaches optimal on multi-turn traffic with 91.6 percent hit rate while lfu reaches only 79.4 percent because long sessions inflate frequency counts: eviction policy ranking is workload-composition-dependent — measurement — https://dl.acm.org/doi/pdf/10.1145/3805652

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The workload-dependent eviction ranking quantified: temporal locality favors recency policies while structural reuse favors frequency — no single eviction policy serves mixed workloads. Cache policy selection requires knowing the traffic composition. Validates the workload-shaped findings at the cache-policy layer.
