# Wave: entry 3499 (2026-12-26)

## 3499. a higher reclaim-to-scan ratio produces better performance in only 6 of 9 measured cases: optimizing the visible metric causes the policy to prefer easily-reclaimed pages over correct eviction decisions — measurement — https://dl.acm.org/doi/full/10.1145/3731599.3767537

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The reclaim-metric gaming effect documented: pages easy to reclaim are not pages worth reclaiming — the kernel-visible efficiency metric rewards the wrong target. Replicates the measurement-distortion pattern inside the kernel own statistics. Diagnostic ratios built on scan counts can certify regressions as improvements.
