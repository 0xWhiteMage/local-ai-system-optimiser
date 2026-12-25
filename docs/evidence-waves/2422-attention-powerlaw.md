# Wave: entry 2422 (2026-12-25)

## 2422. attention follows power law distribution: small heavy hitter token set carries most attention weight — eviction of them collapses generation — measurement — https://arxiv.org/html/2306.14048v3
- Grade: A- (controlled measurement)
- Bucket: inference-architecture. The mechanistic basis of kv compression: attention mass concentrates in few tokens, so most of the cache is dead weight — in principle. Eviction quality depends on identifying the heavy hitters correctly, which is workload-dependent per the compression-benchmark evidence. Explains why kv compression can work at all and why it sometimes catastrophically fails: correctness hangs on the identification heuristic.
