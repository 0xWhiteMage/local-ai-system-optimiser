# Wave: entry 4026 (2026-12-26)

## 4026. cache-aware routing achieves 99 percent cached tokens on repeat requests versus 42 percent for naive service routing cutting median ttft from 834ms to 115-132ms: routing is a 7x latency lever — measurement — https://todea.co.kr/en/blog/inference-routing-benchmark

- Grade: B+ (controlled measurement)
- Bucket: serving. The routing leverage quantified: cache-aware placement determines whether prefix caching works at all since naive routing scatters repeated prefixes across replicas — routing policy is a first-order cache variable. Cache value is routing-determined. Load balancing is cache management.
