# Wave: entry 4215 (2026-12-26)

## 4215. speculative decoding speedup declines from 1.73x at batch-1 to 1.21x at batch-128 because compute used for verification competes with useful work: sd benefit inverts with scale — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/554e056fe2b6d9fd27ffcd3367ae1267-Paper-Conference.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The speculation inversion quantified: sd helps when memory-bound idle compute exists but hurts when compute is already utilized making speculation benefit depend on spare capacity — sd is a capacity tradeoff. Small batch wins. Large batch loses. Compute is not free.
