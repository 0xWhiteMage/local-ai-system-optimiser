# Wave: entry 1583 (2026-12-24)

## 1583. multiquery attention scales context 32-64x further because kv cache capacity dominates: attention takes only 8-31 percent of runtime even at 32k context — scaling measurement — https://proceedings.mlsys.org/paper_files/paper/2023/file/c4be71ab8d24cdfb45e3d06dbfca2780-Paper-mlsys2023.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: attention-mechanics. KV cache layout determines feasible context: optimized multiquery layouts fit 32-64x longer contexts than multihead baselines at fixed memory. As context grows, KV loading dominates inference time — making cache-capacity the binding constraint on long-context serving. Memory capacity planning for long-context serving is KV-architecture-dependent first, GPU-count-dependent second.
