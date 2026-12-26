# Wave: entry 4174 (2026-12-26)

## 4174. large batch inference remains memory-bound with dram bandwidth saturation as primary bottleneck not compute-bound as literature claims: batch performance plateau is memory-limited — measurement — https://arxiv.org/html/2503.08311v2

- Grade: A- (controlled measurement)
- Bucket: serving. The batch plateau mechanism corrected: throughput saturation at large batch is memory bandwidth saturation not compute saturation making memory optimization the correct lever even at scale — batching does not escape bandwidth. Compute is idle. Memory is saturated.
