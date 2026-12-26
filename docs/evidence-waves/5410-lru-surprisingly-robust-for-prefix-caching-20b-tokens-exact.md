# Wave: entry 5410 (2026-12-26)

## 5410. analysis of 20 billion production tokens across 14 eviction algorithms shows simple lru competitive with sophisticated policies because session pacing makes recency an unusually strong predictor making fancy eviction low value — production trace analysis — https://arxiv.org/abs/2609.28870v3

- Grade: A (production trace analysis, 20B tokens)
- Bucket: kv-evidence. The eviction sophistication ceiling: lru nearly optimal for prefix caching because agentic reuse is recency structured making complex eviction policies unnecessary — measured production at scale.
