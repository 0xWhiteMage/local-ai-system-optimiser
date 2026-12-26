# Wave: entry 4262 (2026-12-26)

## 4262. execution time remains nearly constant until batch size exceeds 32 then increases: decode batching has a saturation point at batch-32 beyond which batching stops helping throughput — measurement — https://arxiv.org/abs/2503.08311

- Grade: A- (controlled measurement)
- Bucket: serving. The batching saturation quantified: decode throughput gains from batching stop at batch-32 making larger batches useless for decode — batching saturates at 32. Beyond is waste. Decode has a batch limit.
