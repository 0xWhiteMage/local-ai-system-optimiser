# Wave: entry 3667 (2026-12-26)

## 3667. increasing batch size improves absolute throughput but systematically reduces speculative decoding relative speedup with the effect amplified for larger models: speculation is a small-batch technique — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/554e056fe2b6d9fd27ffcd3367ae1267-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: inference-physics. The speculation-batch antagonism quantified on production engines: speculation spends compute that batching already uses so the techniques compete for the same resource — the larger the batch the less spare compute exists. Verification dominates execution cost. Validates the speculation crossover findings at production scale.
