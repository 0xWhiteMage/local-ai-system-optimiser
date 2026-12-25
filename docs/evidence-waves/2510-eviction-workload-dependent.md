# Wave: entry 2510 (2026-12-25)

## 2510. prefix cache eviction optimum is workload dependent: frequency wins structural reuse, recency wins multi turn — persistent frequency closes 14-27 percent of lru gap but loses on recency heavy workloads — controlled measurement — https://doi.org/10.1109/isai-nlp71652.2026.11833437
- Grade: A- (controlled measurement with live-engine validation)
- Bucket: serving-config. The cache-eviction landscape measured properly: lru is not optimal but neither is any fixed alternative — the winner depends on reuse structure. An advisor selecting per-workload wins everywhere: the correct eviction policy is a measured-per-deployment decision, not a configuration default. The caching evidence line matures: workload-aware selection beats policy improvement.
