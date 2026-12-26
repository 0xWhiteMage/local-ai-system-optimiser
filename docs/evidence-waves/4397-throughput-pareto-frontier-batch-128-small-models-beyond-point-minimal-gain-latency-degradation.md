# Wave: entry 4397 (2026-12-26)

## 4397. for small models the throughput pareto frontier appears at batch size 128 beyond which doubling batch yields minimal throughput improvement at considerable latency degradation — measurement — https://arxiv.org/abs/2404.03353

- Grade: B+ (controlled measurement)
- Bucket: serving. The batch saturation point quantified: batching benefits stop at 128 for small models making larger batches pure latency cost — batch has optimum. Diminishing returns exact. More is worse.
