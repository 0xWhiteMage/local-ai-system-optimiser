# Wave: entry 3865 (2026-12-26)

## 3865. kv caching speeds generation 1.3-8.6x depending on context length and model but apparent speedup changes substantially under memory pressure: cache benefit is workload-and-system-dependent — measurement — https://www.mdpi.com/2079-9268/16/4/52

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The cache-benefit variability quantified: speedup scales with context length because recomputation cost grows — but the benefit evaporates when memory pressure forces eviction. Cache value is conditional on the memory environment not just the workload. Kv caching is a memory-speed trade whose value depends on available memory.
