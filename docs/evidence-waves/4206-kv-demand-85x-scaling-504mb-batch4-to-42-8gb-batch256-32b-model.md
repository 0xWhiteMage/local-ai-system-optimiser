# Wave: entry 4206 (2026-12-26)

## 4206. kv cache demand surges from 504mb at batch-4 to 42.8gb at batch-256 for a 32b model: memory demand scales 85x across practical batch range making capacity requirements batch-size-dominated — measurement — https://dl.acm.org/doi/full/10.1145/3832810.3832894

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The kv batch scaling quantified: cache memory grows 85x across practical batch sizes making memory capacity requirements dominated by concurrency not model size — memory is batch-determined. Batch size is capacity. Model size is secondary.
