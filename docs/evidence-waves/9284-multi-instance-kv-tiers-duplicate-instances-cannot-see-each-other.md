# Wave: entry 9284 (2026-12-26)

## 9284. Multi-instance KV caching uses aggregate capacity poorly: tiers keep duplicate copies, instances cannot see each other caches, and eviction policies model prefix reuse only coarsely — treating each block as one globally shared logical object and reclaiming duplicates first is the correct framing; duplication is the first-order capacity waste. https://arxiv.org/abs/2612.16206

- Grade: A-
- Bucket: memory-hierarchy
