# Wave: entry 3295 (2026-12-26)

## 3295. proactive compaction reduces hugepage allocation run time from 27 minutes to 4 minutes: background compaction beats on-demand by 7x for high-order allocation workloads — measurement — https://lwn.net/Articles/817905/

- Grade: B+ (kernel developer measurement)
- Bucket: linux-memory. The proactive-compaction magnitude quantified: paying compaction cost in the background rather than at allocation time is a 7x latency win for hugepage-heavy workloads. Validates the kernel's own design direction and explains compaction_stall behavior: reactive compaction is the expensive path. The trade is background cpu for allocation latency.
