# Wave: entry 3288 (2026-12-26)

## 3288. systematic eviction study: policy orderings reverse across workloads — in some workloads fifo matches lru within 0.012 points — workload-aware policies beat the best baseline only 1.5-3.9 percent — measurement — https://arxiv.org/abs/2608.20280

- Grade: A- (peer-reviewed measurement)
- Bucket: kv-cache. The eviction-policy marginalism documented: sophisticated eviction buys single-digit improvements over simple lru and ordering depends on workload — the cache policy space is much flatter than the literature suggests. Larger caches tolerate worse policies. Eviction tuning is a marginal lever compared to capacity.
