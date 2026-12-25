# Wave: entry 2582 (2026-12-25)

## 2582. kv cache reuse in production is skewed: reuses between single turn requests equally important as multi turn — characterization at large cloud provider — atc — https://www.usenix.org/conference/atc25/presentation/wang-jiahao
- Grade: A (peer-reviewed production characterization)
- Bucket: inference-architecture. Production cache behavior contradicts synthetic workload assumptions: reuse patterns are skewed across requests and single turn sharing matters as much as multi turn. Cache eviction policy designed for multi turn conversation alone misses half the value. Production measurement trumps workload intuition — validates the measurement over reasoning posture in cache design.
