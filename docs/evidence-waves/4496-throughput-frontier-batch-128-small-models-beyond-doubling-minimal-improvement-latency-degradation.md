# Wave: entry 4496 (2026-12-26)

## 4496. throughput pareto frontier appears at batch size 128 for small models beyond which doubling batch yields minimal improvement at considerable latency cost making batch 128 the saturation point — measurement — https://arxiv.org/abs/2404.03353

- Grade: B+ (controlled measurement)
- Bucket: serving. The batch saturation documented: throughput gains stop at batch-128 for small models making larger batches pure latency cost without throughput benefit — batch saturates at 128. Beyond is waste. Latency only cost.
