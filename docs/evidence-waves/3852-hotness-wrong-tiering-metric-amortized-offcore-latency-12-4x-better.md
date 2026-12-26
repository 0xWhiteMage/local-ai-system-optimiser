# Wave: entry 3852 (2026-12-26)

## 3852. hot data is not always performance-critical: tiering by amortized offcore latency — accounting for memory-level parallelism — outperforms hotness-based policies by up to 12.4x — measurement — https://nllqi2fkfy-prod.usenix.org/system/files/osdi25-liu.pdf

- Grade: A+ (osdi measurement)
- Bucket: linux-memory. The tiering-metric inversion at osdi: access frequency is a proxy for performance impact but the proxy breaks because parallel accesses hide latency — the correct placement criterion is contribution to critical-path stalls not hotness. Even state-of-the-art tiering systems optimize the wrong quantity. Memory management metrics are misaligned with what matters.
