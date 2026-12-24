# Wave: entry 1109 (2026-12-24)

## 1109. proactive compaction design and latency evidence — Nitin Gupta (upstream author) — https://nitingupta.dev/post/proactive-compaction/
- Grade: A- (upstream author documentation with allocation-latency measurements)
- Bucket: compaction-mechanics. vm.compaction_proactiveness drives kcompactd background compaction scored by per-zone external fragmentation; the author's measurements show order-9 allocation latency falling sharply with proactive compaction — the mechanism documentation behind the sysfs the project already surfaces read-only.
