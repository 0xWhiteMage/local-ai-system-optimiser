# Wave: entry 3807 (2026-12-26)

## 3807. tiered kv cache with cpu memory offload improves inference latency 1.5-2x over gpu-only eviction policies while offload transfer costs only 1-6 percent of latency — measurement — https://dl.acm.org/doi/pdf/10.1145/3749168

- Grade: A- (peer-reviewed measurement)
- Bucket: kv-cache. The cache-tiering evidence: extending prefix cache into cpu memory pays because transfer cost is small relative to recomputation — hotness-aware placement beats single-tier eviction policies. Cache capacity is extensible beyond gpu memory with positive returns. Memory hierarchy benefits apply to inference caches.
