# Wave: entry 3658 (2026-12-26)

## 3658. hugepages reduce dtlb misses 95-68 percent yet application runtime stays near unity because the workloads are not tlb-bound: miss reduction is necessary but not sufficient for benefit — measurement — https://arxiv.org/abs/2207.13685

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The hugepage disconnect replicated in hpc: eliminating nearly all translation cost yields nothing when translation was never the bottleneck — benefit requires the workload to actually be translation-limited. Explains why hugepage results vary wildly: the precondition is workload-specific. Validates the workload-shaped thp findings.
