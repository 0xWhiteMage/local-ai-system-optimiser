# Wave: entry 2003 (2026-12-25)

## 2003. zswap costs 10.29 percent execution time on memory-sensitive workloads even at production-tuned settings: compression is never free — flink/redis production measurement — https://doi.org/10.1145/3828523.3857053
- Grade: A (peer-reviewed production measurement)
- Bucket: memory-compression. The honest cost of transparent memory compression quantified: double-digit overhead on memory-sensitive workloads even after optimization, reduced to 2.13% only with kernel modifications that don't exist upstream. Memory savings are real (25% reclaim target in production) but the tradeoff is explicit: you are buying capacity with cpu. For inference hosts the calculation depends on whether the alternative is not fitting the model at all — consistent with the project's read-only advisory posture.
