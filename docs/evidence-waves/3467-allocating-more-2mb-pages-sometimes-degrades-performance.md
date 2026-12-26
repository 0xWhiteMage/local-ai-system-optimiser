# Wave: entry 3467 (2026-12-26)

## 3467. in some cases allocating more 2mb hugepages to an application degrades its performance: hugepage benefit is not monotone in coverage — measurement — https://www.systor.org/2018/pdf/systor18-19.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The non-monotone hugepage effect documented: partial coverage can be worse than either extreme — the benefit depends on whether hot regions specifically are backed not total coverage. Complicates the thp story further: even within one application more hugepages is not better. Coverage percentage is the wrong metric.
