# Wave: entry 4010 (2026-12-26)

## 4010. decode throughput saturation is governed by total active context not batch size alone: 256x batch yields only 33.8x throughput with execution time rising 6x — batch scaling is context-limited — measurement — https://arxiv.org/html/2503.08311v2

- Grade: A- (controlled measurement)
- Bucket: serving. The batch saturation mechanism identified: kv memory traffic scales with total active context making large batches memory-saturated regardless of count — throughput plateaus are memory arithmetic not scheduling. Batch scaling limits are memory-derived. Capacity arithmetic must use context totals.
