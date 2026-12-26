# Wave: entry 4200 (2026-12-26)

## 4200. fancy cache eviction policies fail for llm prefix reuse because request-level residency constraints change the fundamental caching problem: classical eviction wisdom does not transfer — measurement — https://arxiv.org/abs/2609.28870

- Grade: A- (controlled measurement)
- Bucket: serving. The eviction transfer failure documented: cache replacement policies optimized for traditional caching fail because prefix caching requires all-or-nothing request residency making eviction a constraint-satisfaction problem not a frequency-recency problem — classical caching wisdom is void. Residency changes everything. Fancy eviction backfires.
