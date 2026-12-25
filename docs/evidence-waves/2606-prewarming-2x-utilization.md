# Wave: entry 2606 (2026-12-25)

## 2606. serverless gpu inference predictive prewarming doubles utilization and cuts costs 32-58 percent: cold starts dominate bursty workloads — measurement — https://doi.org/10.1145/3795154.3795363
- Grade: A- (peer-reviewed measurement)
- Bucket: inference-architecture. The cold start economics quantified: utilization doubles with predictive warming because model loading time dominates burst response. For self hosted inference the lesson is keep models loaded — keep alive configuration is worth real capacity. Validates the memory-headroom-for-caching posture.
