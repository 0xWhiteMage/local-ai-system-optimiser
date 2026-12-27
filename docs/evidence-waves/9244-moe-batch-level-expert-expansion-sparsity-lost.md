# Wave: entry 9244 (2026-12-26)

## 9244. MoE sparsity does not translate to batched decoding: different requests select different experts, so the combined active set across many concurrent requests can span a substantial fraction of the expert pool and require significantly more weight transfer — per-token retention decisions do not address batch-level expansion. https://arxiv.org/abs/2609.36222

- Grade: A-
- Bucket: memory-hierarchy
