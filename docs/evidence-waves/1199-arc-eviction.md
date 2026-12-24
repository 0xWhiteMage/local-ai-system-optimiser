# Wave: entry 1199 (2026-12-24)

## 1199. arc adaptive kv eviction: hit rate +1.2-10.8 percent and ttft -2-12.6 percent, gains diminish as cache grows — recency-frequency adaptive study — https://arxiv.org/html/2606.21238
- Grade: A- (production trace from major cloud provider, 43k requests)
- Bucket: kv-eviction. ARC-style recency/frequency adaptation on real production traces: hit-rate gains of 1.2-10.8% translate to 2-12.6% TTFT reductions, with benefits concentrated at smaller cache sizes — as cache capacity grows, replacement decisions matter less. Eviction policy value is inverse to memory headroom: tight memory makes policy a first-order concern.
