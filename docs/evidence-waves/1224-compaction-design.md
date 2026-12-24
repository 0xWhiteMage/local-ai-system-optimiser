# Wave: entry 1224 (2026-12-24)

## 1224. vm.compaction_proactiveness mechanism: kcompactd background compaction against fragmentation score, default 20 — upstream design — https://nitingupta.dev/post/proactive-compaction/
- Grade: A- (upstream author documentation, measured on fragmented 1TB system)
- Bucket: compaction. The proactive-compaction design documented by its author: kcompactd threads periodically score per-node fragmentation and compact in the background when it exceeds thresholds derived from vm.compaction_proactiveness (default 20) — avoiding direct-compaction allocation latency spikes for hugepage users. The tunable is a latency/background-work trade-off, not a free performance knob: higher values burn CPU to reduce allocation latency variance.
