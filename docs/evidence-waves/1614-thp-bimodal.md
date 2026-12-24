# Wave: entry 1614 (2026-12-24)

## 1614. thp compaction latency is bimodal and tail-selective: postgresql oltp p99.9 up 396 percent under always while medians are unaffected — the secondary peak coincides exactly with compaction events — formal analysis — https://doi.org/10.5120/ijca0d863fc2cc22
- Grade: A- (formal analysis with measurements)
- Bucket: memory-management. The compaction tax is precisely characterized: OLAP scans improve 18% under THP always while OLTP P99.9 degrades 396% — median latency unchanged. The latency distribution goes bimodal with the secondary peak exactly at compaction events. Crucially, madvise preserves nearly all the OLAP win (18.1%) with only 12% tail regression — selective hugepage use captures the benefit without the tax. The strongest evidence yet for the project's tiering: selective-madvise dominates both never and always.
