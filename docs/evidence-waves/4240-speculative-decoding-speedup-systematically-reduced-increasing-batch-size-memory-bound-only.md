# Wave: entry 4240 (2026-12-26)

## 4240. speculative decoding speedup is systematically reduced as batch size increases because benefit exists only when memory-bound: sd is a single-user optimization that disappears at scale — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/554e056fe2b6d9fd27ffcd3367ae1267-Paper-Conference.pdf

- Grade: A (peer-reviewed measurement, MLSys)
- Bucket: serving. The sd batch inversion confirmed: speculative decoding benefit inverts with batch size making it a single-user technique not a serving optimization — sd is for lonely users. Batching kills the benefit. Memory-bound only.
