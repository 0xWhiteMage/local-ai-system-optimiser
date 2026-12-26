# Wave: entry 2753 (2026-12-26)

## 2753. prefix cache eviction must be heterogeneous-workload-aware: session reuse and structural reuse patterns differ per task type — unified policy improves hit rates 17 percent and latency 3.63x over lru — peer-reviewed measurement — https://doi.org/10.1145/3805652

- Grade: A- (peer-reviewed measurement)
- Bucket: serving-architecture. The eviction-policy answer is workload-mix-dependent, now with mechanism: conversational traffic reuses by session, api traffic reuses structurally — one policy cannot serve both because they are different reuse shapes, not just different intensities. Lru's robustness documented earlier is a mixture-averaged artifact. Engine-owned but capacity-relevant: cache configuration is a traffic-shape question first.
