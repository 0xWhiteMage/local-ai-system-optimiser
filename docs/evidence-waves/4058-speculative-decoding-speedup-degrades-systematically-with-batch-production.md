# Wave: entry 4058 (2026-12-26)

## 4058. speculative decoding speedup degrades from 1.73x to 1.21x as batch grows to 128 with substantial gaps below theoretical bounds: production sd value is batch-regressive — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/554e056fe2b6d9fd27ffcd3367ae1267-Paper-Conference.pdf

- Grade: A (mlsys production measurement)
- Bucket: serving. The sd production reality quantified: verification dominates execution and speedups shrink exactly where serving operates making speculation a low-batch optimization misapplied to production — speculation trades compute for latency only where compute is idle. Sd is a batch-1 technique. Production serving blunts speculation.
