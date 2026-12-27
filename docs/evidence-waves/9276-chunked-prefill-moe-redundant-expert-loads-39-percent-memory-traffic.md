# Wave: entry 9276 (2026-12-26)

## 9276. Chunked prefill incurs substantial overhead in MoE models: splitting prompts along the token dimension forces redundant expert weight loads increasing memory traffic by up to 39% and inflating energy — token-dimension chunking reloads experts per chunk; layered prefill (layer-group partitioning) sustains stall-free decoding without the redundant loads. https://arxiv.org/abs/2510.08055

- Grade: A
- Bucket: memory-hierarchy
