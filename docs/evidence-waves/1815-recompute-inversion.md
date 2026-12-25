# Wave: entry 1815 (2026-12-25)

## 1815. recompute can beat loading: for short prefixes or fast gpus, recomputation is faster than external cache retrieval — cache value depends on transfer granularity and is workload-dependent — py-kvcache characterization — https://atlarge-research.com/pdfs/2026-kanichai-py-kvcache.pdf
- Grade: A- (systematic characterization across tiers and traces)
- Bucket: memory-management. The external-kv-cache value inversion quantified: caching is not universally beneficial — the recompute-versus-fetch crossover is a function of prefix length and gpu speed. Faster gpus shrink the window where caching helps because recompute gets cheaper while fetch cost stays constant. Operational consequence: cache-tier value must be re-evaluated at every hardware upgrade, and assumptions calibrated on slower hardware invert.
