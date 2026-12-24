# Wave: entry 1498 (2026-12-24)

## 1498. global kv cache beats local: up to 136 percent higher hit rates in production serving — mooncake cache measurement — https://nllqi2fkfy-prod.usenix.org/system/files/fast25-qin.pdf
- Grade: A (peer-reviewed production evaluation)
- Bucket: serving-economics. Cache placement multiplies hit rate: a global KV-cache layer reaches up to 136% higher hit rates than per-instance local caches — cache sharing across replicas is a capacity multiplier. Memory spent on shared caching returns more than memory spent on replication: the hit-rate arithmetic favors pooling.
