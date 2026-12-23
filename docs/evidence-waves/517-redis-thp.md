# Wave: entries through 517 (2026-12-24)

517. Redis THP fork/CoW latency evidence (A- vendor documentation + measured): fork-persistence through hugepages CoW-copies nearly the whole process memory — 0.25ms per 2M hugepage fault measured; workload-specific mechanism that doesn't transfer to inference engines, confirming the madvise-tiering for mixed workloads
