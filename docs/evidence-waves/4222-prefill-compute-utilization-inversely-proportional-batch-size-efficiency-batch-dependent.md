# Wave: entry 4222 (2026-12-26)

## 4222. prefill compute utilization is inversely proportional to batch size and input length: prefill efficiency degrades as batching increases making prefill optimization anti-correlated with throughput optimization — measurement — https://doi.org/10.1145/3809481.3816482

- Grade: A- (controlled measurement)
- Bucket: serving. The prefill efficiency inversion documented: larger batches reduce per-token prefill compute efficiency making prefill throughput optimization self-defeating at scale — prefill efficiency inverts with batch. Batching helps throughput hurts efficiency. The tradeoff is structural.
