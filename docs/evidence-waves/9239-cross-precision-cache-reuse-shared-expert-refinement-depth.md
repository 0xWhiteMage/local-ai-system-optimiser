# Wave: entry 9239 (2026-12-26)

## 9239. Treating each bit-width of the same expert as an independent object prevents cross-precision cache reuse — overlapping data is fetched repeatedly; precision should instead denote the refinement depth of one shared expert state with prefix-compatible storage, storing each expert once. https://arxiv.org/abs/2611.03173

- Grade: A-
- Bucket: memory-hierarchy
