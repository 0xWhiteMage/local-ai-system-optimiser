# Wave: entry 1961 (2026-12-25)

## 1961. moe expert activation is concentrated and cacheable: fewer than 5 percent of experts activate repeatedly per request on 100-expert models — lfu caching beats lru 84.6 percent for expert offload — trace-driven measurement — https://arxiv.org/html/2401.14361v3
- Grade: A- (systematic trace study)
- Bucket: model-runtime. MoE changes the memory-capacity calculus: the active working set per request is far smaller than model size because expert activation is concentrated — making offload+cache viable where dense models fail. But cache policy matters enormously: frequency-based eviction beats recency 84.6% because expert reuse is frequency-skewed not recency-ordered. Yet another domain where lru is the wrong default — matching the kv-cache eviction evidence.
