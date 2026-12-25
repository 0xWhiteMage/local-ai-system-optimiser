# Wave: entry 2120 (2026-12-25)

## 2120. lru is surprisingly robust for prefix caching across 20 billion production tokens: recency dominates because sessions pace steadily — but single-turn prevalence and skewed footprints leave headroom — large-trace analysis — https://arxiv.org/pdf/2609.28870v3
- Grade: A- (production-trace analysis, 14 algorithms compared)
- Bucket: serving-config. The eviction-policy question answered at production scale: fancy algorithms underperform their reputation — lru's structural advantage is that active sessions create recency-correlated reuse. Session footprints span 0.07gb median to 234gb maximum with the top 10 percent holding 76 percent of memory: cache capacity is really about the skew, not the mean. One-hit-wonder filtering and compute-aware eviction are the principled improvements.
