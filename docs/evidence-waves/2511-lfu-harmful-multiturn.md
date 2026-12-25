# Wave: entry 2511 (2026-12-25)

## 2511. lfu actively harmful on recency heavy multi turn workloads: stale session kv inflates access counts — 79 versus 91 percent hit rates — production trace measurement — https://dl.acm.org/doi/pdf/10.1145/3805652
- Grade: A- (production trace measurement)
- Bucket: serving-config. The counterproductive-policy evidence: frequency caching evicts exactly wrong on conversation workloads — long sessions poison the frequency counts. Eviction policy can be worse than the default, measurably — validating conservative defaults and measurement-before-configuration. The inversion structure documented: same policy wins on one workload, loses badly on another.
