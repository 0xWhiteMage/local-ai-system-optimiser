# Wave: entry 1285 (2026-12-24)

## 1285. throughput saturation evolves jointly with batch size input and output length — active-context model — SLIM — https://arxiv.org/html/2607.29575
- Grade: A- (peer-reviewed-preprint with formal saturation model)
- Bucket: batching. Saturation is not batch-size alone: the active-context sum (input lengths plus generated tokens) determines when throughput plateaus — long-context batches saturate at smaller batch sizes than short-context ones. Static max-batch configuration is wrong for mixed workloads: saturation-aware admission must account for context composition.
