# Wave: entry 1555 (2026-12-24)

## 1555. page refaults cost 100x read latency and comprise 31 percent of evicted pages in mobile use: eviction quality determines whether caching works at all — reclaim measurement — https://rausavar.github.io/pubs/liang_atc20.pdf
- Grade: A (peer-reviewed production measurement)
- Bucket: memory-pressure. The refault trap quantified: 31% of evicted pages get faulted back in — each costing 100x memory latency from storage. Eviction accuracy is the difference between cache and thrash: a third of eviction decisions being wrong means the cache is churning. Direct reclaim compounds it — allocations stall waiting for dirty-page flushes. Memory pressure degrades through refault loops before it ever reaches OOM.
