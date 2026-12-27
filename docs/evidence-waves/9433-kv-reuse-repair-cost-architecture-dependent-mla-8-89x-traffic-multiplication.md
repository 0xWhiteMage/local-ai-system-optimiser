# Wave: entry 9433 (2026-12-26)

## 9433. KV-reuse repair measurement on MLA models: repairing forked cache positions with per-head methods (CacheBlend-style) requires unpacking the compressed 512-dimensional latent cache into per-head tensors, multiplying memory and network traffic 8.89x on 16-head DeepSeek-V2-Lite (analytically up to 71x on 128-head V3) — cross-position KV reuse repair costs are architecture-dependent, and MLA compression undermines repair methods designed for per-head caches. https://arxiv.org/abs/2612.21308

- Grade: A-
- Bucket: memory-hierarchy
