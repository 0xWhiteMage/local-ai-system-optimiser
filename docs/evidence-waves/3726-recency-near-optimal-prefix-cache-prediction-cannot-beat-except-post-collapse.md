# Wave: entry 3726 (2026-12-26)

## 3726. production prefix caches achieve 99.4-100 percent of the theoretical optimum with simple lru: statistical prediction converts error into worse evictions and only structural session knowledge beats recency — measurement — https://doi.org/10.83249/fymp-gp24

- Grade: A- (production measurement)
- Bucket: kv-cache. The cache-policy ceiling measured on production hardware: lru already banks essentially all achievable reuse so predictive eviction research is wasted effort in normal operation — the exception is high interleaving where recency collapses to 8-72 percent of opt and structural session holds retain 92-97 percent. Eviction sophistication pays only past the recency horizon.
