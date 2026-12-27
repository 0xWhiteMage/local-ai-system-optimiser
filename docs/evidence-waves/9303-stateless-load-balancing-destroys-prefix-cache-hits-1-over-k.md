# Wave: entry 9303 (2026-12-26)

## 9303. Stateless load balancing destroys prefix caching: round-robin and least-connection proxies assign each request independently, so a multi-turn request reaches the replica holding its prior KV cache with probability 1/K across K workers — in an 8-replica cluster, 87.5% of multi-turn requests miss the local cache and recompute prior tokens; cache-affinity routing is first-order infrastructure. https://arxiv.org/abs/2612.22988

- Grade: A
- Bucket: memory-hierarchy
