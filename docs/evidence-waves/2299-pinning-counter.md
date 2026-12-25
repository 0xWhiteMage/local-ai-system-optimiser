# Wave: entry 2299 (2026-12-25)

## 2299. os-default thread placement often competitive with manual pinning on hybrid cpus: scheduling configuration effects are model-and-batch-dependent — laptop measurement — https://doi.org/10.1145/3746467.3801520
- Grade: B+ (controlled measurement)
- Bucket: kernel-config. The honest counterweight on pinning: on hybrid architectures the scheduler often does fine — pinning wins are workload-dependent not universal. Oversubscription (more threads than pinned cores) measurably hurts. Matches the pattern: affinity tuning is situational, which is why forced pinning is correctly outside the project's os-level scope.
