# Wave: entry 4762 (2026-12-26)

## 4762. lru kv cache eviction causes unrelated workloads to flush each others caches while recency-frequency adaptive eviction improves hit rate 10.8 percent and reduces ttft 12.6 percent — measurement — https://arxiv.org/html/2606.21238

- Grade: B+ (controlled measurement)
- Bucket: serving. The lru structural flaw: pure recency eviction lets dissimilar workloads destroy each others cache making frequency-awareness necessary for multi-tenant serving — mutual flushing. eviction-shaped. engine-owned.
