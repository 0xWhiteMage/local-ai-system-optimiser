# Wave: entry 5112 (2026-12-26)

## 5112. lru evicts valuable multi-turn kv entries when single-turn requests flood the system because reuse time is longer making recency policy backwards for mixed workloads — production measurement — https://arxiv.org/html/2506.02634v3

- Grade: A+ (production measurement, ATC)
- Bucket: serving-evidence. The lru inversion measured: flooding single-turn traffic evicts high-value multi-turn state making recency structurally wrong — production validated.
