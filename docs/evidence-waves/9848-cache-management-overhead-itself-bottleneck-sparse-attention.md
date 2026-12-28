# Wave: entry 9848 (2026-12-26)

## 9848. RetroInferV2 measurement for training-free sparse attention with CPU-offloaded KV: a parallel GPU-side CLOCK cache-management kernel accelerates cache management by up to 7.3x — the eviction bookkeeping itself, not the attention math, was a first-order bottleneck — while second-order error correction using diagonal cluster variance narrows the accuracy gap to full attention by over 30% on RULER and 80% on LongBench without fetching additional tokens, and fused kernels cut attention latency by up to 81.7%. Sparse-attention systems carry hidden bookkeeping costs that dominate when the attention itself is already cheap: the overhead of deciding what not to read can exceed the saving from not reading it. Cache management is a compute cost that scales with the policy complexity, and policy quality improvements are free only when estimation reuses already-fetched statistics. System codesign, not algorithmic sparsity alone, determines whether sparse attention pays. https://arxiv.org/abs/2612.25912

- Grade: A-
- Bucket: memory-hierarchy
