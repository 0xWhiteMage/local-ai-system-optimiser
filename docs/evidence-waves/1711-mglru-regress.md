# Wave: entry 1711 (2026-12-24)

## 1711. mglru production regressions quantified: 1gb less usable memory than dual-list lru on 16gb devices, page-cache-dependent workloads regress because working-set detection misidentifies — lwn plus production-scale study — https://lwn.net/Articles/1072866/
- Grade: A- (peer-reviewed production-scale + kernel maintainer discussion)
- Bucket: memory-management. The modern replacement for the kernel's page reclaim has real regressions: page-cache-heavy workloads suffer because the PID controller misidentifies the working set, and no swappiness value recovers the loss. MGLRU-FG (merged for Linux 7.5) claims the fix. Distribution kernel choice now determines which reclaim behaviour you get — the kernel-version-is-a-performance-variable finding extends to reclaim policy, and the regression direction is workload-dependent.
