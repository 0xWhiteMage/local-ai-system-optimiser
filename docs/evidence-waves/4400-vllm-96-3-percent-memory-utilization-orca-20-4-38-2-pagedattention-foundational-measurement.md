# Wave: entry 4400 (2026-12-26)

## 4400. vllm achieves 96.3 percent kv cache memory utilization versus 20.4-38.2 percent for orca contiguous allocation: paging eliminates fragmentation as the foundational memory management win — measurement — https://arxiv.org/abs/2309.06180

- Grade: A (peer-reviewed, SOSP)
- Bucket: serving. The pagedattention baseline quantified: contiguous allocation wastes 60-80 percent of kv memory making paging the single largest memory optimization in serving — paging wins 5x. Fragmentation dominates. Memory management is capacity.
