# Wave: entry 4100 (2026-12-26)

## 4100. local dram caching supports only up to 50 percent of theoretical cache hit rate making distributed global cache essential: cache capacity is hit-rate-limiting — measurement — https://dl.acm.org/doi/full/10.1145/3773772

- Grade: A+ (production architecture measurement)
- Bucket: serving. The cache capacity ceiling quantified at mooncake scale: single-node memory cannot hold enough kv cache to realize most potential hits making cache hit rate a capacity-distributed-systems problem not an algorithm problem — cache effectiveness is capacity-bound. Local caching is half the value. Hit rates need distributed memory.
