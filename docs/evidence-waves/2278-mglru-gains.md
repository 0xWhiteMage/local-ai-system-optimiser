# Wave: entry 2278 (2026-12-25)

## 2278. mglru outperforms 2q lru 25-56 percent under memory constraint for some workloads but optimum is workload-dependent for hpc — measurement — https://doi.org/10.1145/3731599.3767537
- Grade: A- (controlled measurement)
- Bucket: memory-management. The mglru evidence balanced: real gains under memory pressure for recency-frequency workloads (memcached, redis) but workload-dependent for scientific computing. The reclamation policy question has no universal answer — matches the project's read-only treatment of memory-management internals. Gains appear exactly when memory is constrained — the regime inference hosts live in.
