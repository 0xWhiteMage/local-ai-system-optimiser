# Wave: entry 2385 (2026-12-25)

## 2385. cached prefix input is 97.4 percent of tokens and 72.9 percent of api cost in agentic workloads: median request 129k input tokens of which only 500 uncached — production measurement — https://data.agentic-system.org/pdf/paper/from-requests-to-sessions.pdf
- Grade: A (production measurement)
- Bucket: serving-config. The cache economics of agentic serving quantified: prefix caching is not an optimization but the entire cost structure. Uncached serving of agent workloads costs multiples more. Cache hit rate is the single most important serving metric for agent workloads — validating the cache-thrashing-cliff and retention-cost evidence at scale.
