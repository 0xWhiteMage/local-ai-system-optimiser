# Wave: entry 3682 (2026-12-26)

## 3682. throughput rises initially but exhibits diminishing returns with batch while average decoding latency grows monotonically: the trade-off curve is consistent across model families making batch size the critical control — measurement — https://arxiv.org/abs/2512.01644

- Grade: B+ (controlled measurement)
- Bucket: serving. The batch trade-off curve documented systematically: throughput gains flatten while latency costs accelerate so no batch size is universally correct — the operating point is an slo decision not a performance decision. Latency doubles from batch-256 to batch-512 for minimal throughput gain. Serving configuration is fundamentally multi-objective.
