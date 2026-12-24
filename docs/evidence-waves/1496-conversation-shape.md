# Wave: entry 1496 (2026-12-24)

## 1496. multi-turn conversation workloads carry 40 percent prefix-cache hit rates with 12k average context: production trace characterization — mooncake production analysis — https://dl.acm.org/doi/full/10.1145/3773772
- Grade: A (peer-reviewed production analysis)
- Bucket: workload-characterization. Production conversation shape: requests average 12k tokens context reaching 128k, with ~40% prefix-cache hit ratio from multi-turn structure. KV-cache capacity planning is dominated by conversational reuse — cache-aware serving isn't optional at this context scale, and cache hit rate is a first-order capacity variable.
