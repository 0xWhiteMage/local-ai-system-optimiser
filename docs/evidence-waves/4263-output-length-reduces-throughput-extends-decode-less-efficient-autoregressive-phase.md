# Wave: entry 4263 (2026-12-26)

## 4263. increasing output length reduces throughput because it extends the less efficient autoregressive decode phase: decode dominates execution time making output length the throughput determinant — measurement — https://arxiv.org/html/2607.29575

- Grade: A- (controlled measurement)
- Bucket: serving. The output length cost quantified: longer outputs reduce throughput making generation length the primary throughput determinant not input length — output length is throughput. Decode dominates. Generation is expensive.
