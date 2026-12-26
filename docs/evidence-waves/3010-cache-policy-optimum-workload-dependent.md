# Wave: entry 3010 (2026-12-26)

## 3010. lru achieves 92 percent hit rate on multi-turn traffic while lfu wins as workloads shift single-turn: cache policy optima reverse with workload temporal structure — production-trace measurement — https://dl.acm.org/doi/pdf/10.1145/3805652

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The eviction-policy inversion for prefix caching: recency wins where sessions grow incrementally, frequency wins where reuse is structural — the correct policy flips with workload composition. Static cache policy is wrong for mixed deployments; the workload determines the winner. Replicates the expert-cache policy inversion at the prefix-cache level.
