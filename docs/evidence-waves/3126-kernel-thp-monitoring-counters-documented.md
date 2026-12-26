# Wave: entry 3126 (2026-12-26)

## 3126. the kernel documents thp health ratios: thp fault fallback over total fault allocations is the fragmentation-induced failure rate, visible in vmstat — vendor documentation — https://docs.kernel.org/admin-guide/mm/transhuge.html

- Grade: A (vendor documentation)
- Bucket: linux-memory. The thp observability surface documented: the kernel exposes allocation success and failure counters that directly measure hugepage viability on a running system — thp health is measurable per-host rather than debatable in general. Read-only evidence supporting tier decisions: operators can measure their own thp failure rate instead of guessing. Doctor detection candidate material.
