# Wave: entry 3165 (2026-12-26)

## 3165. proactive compaction uses a per-zone external fragmentation score against a proactiveness threshold: the tunable controls how eagerly kcompactd works before allocations stall — kernel design documentation — https://nitingupta.dev/post/proactive-compaction/

- Grade: A (kernel developer documentation)
- Bucket: linux-memory. The compaction proactiveness mechanism documented by its author: the sysctl is a fragmentation-response-time tradeoff — higher values spend cpu compacting before need, lower values risk direct-compaction stalls at allocation time. Workload-dependent by design, validating read-only posture: the right value depends on allocation patterns and hugepage usage. Documentation-grade support for the compaction-stall detection.
