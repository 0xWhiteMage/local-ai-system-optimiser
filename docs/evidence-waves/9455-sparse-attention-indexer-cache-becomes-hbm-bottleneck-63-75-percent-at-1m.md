# Wave: entry 9455 (2026-12-26)

## 9455. Sparse-attention memory measurement: once the main KV cache is offloaded to host memory, the sparse-attention indexer cache becomes the HBM bottleneck — 63% of per-request HBM on Qwen3.8-Flash-Next and 75% on DeepSeek V4.1 at 1M tokens; sparse attention does not remove the memory wall, it relocates it to the index structure whose size grows with context exactly as the KV it replaces. https://arxiv.org/abs/2611.25078

- Grade: A
- Bucket: memory-hierarchy
