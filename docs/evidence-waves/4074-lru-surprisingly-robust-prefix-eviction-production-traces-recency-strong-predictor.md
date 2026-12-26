# Wave: entry 4074 (2026-12-26)

## 4074. simple lru matches sophisticated eviction policies on llm prefix caches across production traces because session pacing makes recency an unusually strong predictor — measurement — https://arxiv.org/html/2609.28870v3

- Grade: A- (production trace analysis)
- Bucket: serving. The eviction simplicity result documented: decades of cache research barely beat lru on prefix workloads because reuse structure is recency-dominated — cache eviction sophistication is wasted on llm serving. Simple policies win when structure is simple. Prefix reuse is temporally regular.
