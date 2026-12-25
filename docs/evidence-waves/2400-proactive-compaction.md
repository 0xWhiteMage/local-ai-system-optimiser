# Wave: entry 2400 (2026-12-25)

## 2400. proactive compaction reduces hugepage allocation latency 70-80x: upstream kernel implementation with proactiveness sysctl default 20 — vendor-authored measurement — https://lwn.net/Articles/817905/
- Grade: A (upstream kernel, vendor-authored measurement)
- Bucket: memory-management. The proactive-compaction evidence is upstream and vendor-grade: the kernel author's own measurements show 70-80x latency reduction for high-order allocations. On-demand compaction serves one page then sleeps — burst allocators pay full latency every time. The proactiveness sysctl exists precisely because the default is wrong for hugepage users. Strong evidence input for systems running thp-dependent inference — coupled to the thp question as before.
