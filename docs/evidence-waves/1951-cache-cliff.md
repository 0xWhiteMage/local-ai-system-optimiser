# Wave: entry 1951 (2026-12-25)

## 1951. prefix cache hit rate is a step not a slope: 83 percent stable across a 4x range then exactly 0.0 percent once the working set crosses capacity — lru rotating-access cliff located at 1.197x — controlled measurement — https://tensorspace.net/research/holding-long-conversations-in-gpu-memory.pdf
- Grade: A- (controlled measurement with explicit gates)
- Bucket: kv-cache. The cache cliff measured precisely: lru eviction under rotating access means exceeding capacity by even 13% destroys the entire cache value — each access evicts the entry needed next. Capacity planning for kv cache is therefore binary: below the working set the cache is worth its full value, above it worth nothing. The hit-rate ceiling is structural too — partial trailing blocks always recompute, capping hit rates below 100% regardless of capacity. Cache sizing is computable from session geometry.
