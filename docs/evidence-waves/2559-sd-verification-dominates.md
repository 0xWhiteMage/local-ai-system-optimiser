# Wave: entry 2559 (2026-12-25)

## 2559. speculative decoding verification stage dominates execution time at high batch: the trade additional computation for throughput mechanism inverts when compute becomes scarce — mlsys analysis — https://proceedings.mlsys.org/paper_files/paper/2026/file/554e056fe2b6d9fd27ffcd3367ae1267-Paper-Conference.pdf
- Grade: A (peer-reviewed analysis)
- Bucket: inference-architecture. The mechanism of the inversion nailed: sd trades compute for memory bandwidth savings — the trade is favorable only when compute is idle. At serving scale the verification cost is the bottleneck. Explains why sd marketing numbers (measured batch 1) systematically overstate production value — measurement-context mismatch, mechanized.
