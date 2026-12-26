# Wave: entry 4159 (2026-12-26)

## 4159. attention kernel l2 hit rates drop 81.9 percent as kv scanning transitions the kernel from compute-friendly to memory-bound: attention hardware behavior inverts with context length — measurement — https://arxiv.org/html/2512.01644

- Grade: A- (controlled measurement)
- Bucket: serving. The attention locality inversion quantified: growing context exhausts cache locality making attention kernels memory-bound where they were compute-friendly — attention cost is context-length-dependent. Cache helps short context. Long context is memory-bound.
