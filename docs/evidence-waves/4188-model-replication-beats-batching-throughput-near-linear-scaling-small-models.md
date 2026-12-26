# Wave: entry 4188 (2026-12-26)

## 4188. model replication scales throughput near-linearly 22 to 65 req/s across 3 replicas while batching plateaus: replication outperforms batching for small models because per-instance batch is already saturated — measurement — https://arxiv.org/abs/2404.03353

- Grade: A- (controlled measurement)
- Bucket: serving. The replication advantage documented: partitioning memory across model replicas outperforms larger batches because per-instance batching already saturates memory bandwidth making replication the correct scaling strategy — replication beats batching. Memory partitioning wins. Batch scaling has a ceiling.
