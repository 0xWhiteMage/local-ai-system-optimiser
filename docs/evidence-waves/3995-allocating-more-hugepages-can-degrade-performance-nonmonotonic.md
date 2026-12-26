# Wave: entry 3995 (2026-12-26)

## 3995. hugepage benefit is nonmonotonic: allocating more 2mb pages degrades performance in some workloads while 1gb pages improve over thp — benefit depends on application memory behavior not page count — measurement — https://doi.org/10.1145/3211890.3211918

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The hugepage nonmonotonicity documented: more hugepage coverage is not monotonically better making blanket enablement wrong even where the mechanism helps — the benefit curve has workload-dependent shape including downward regions. Thp tuning is per-application. Confirms experimental tier.
