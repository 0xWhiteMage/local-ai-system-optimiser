# Wave: entries through 528 (2026-12-24)

528. AWS EKS hugepage guidance for ML (A- vendor documentation): a single 1GiB hugepage replaces 262,144 4KiB entries — TLB pressure is an unpredictable-latency source for large-footprint model servers; explicitly not universal since pinned memory is unavailable to other workloads, reinforcing the madvise-tiering
