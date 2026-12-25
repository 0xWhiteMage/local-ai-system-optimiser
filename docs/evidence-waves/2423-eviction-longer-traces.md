# Wave: entry 2423 (2026-12-25)

## 2423. kv eviction at low budgets increases reasoning trace length: cache compression trades memory for inference cost — measurement — https://arxiv.org/html/2512.12008
- Grade: B+ (measurement)
- Bucket: inference-architecture. The compression-cost inversion documented: aggressive kv eviction makes models generate longer reasoning — memory saved is repaid in decode tokens. Total cost of compression includes generation-length inflation, not just quality. Capacity planning must model compression as a cost-shifting decision, not a free win.
