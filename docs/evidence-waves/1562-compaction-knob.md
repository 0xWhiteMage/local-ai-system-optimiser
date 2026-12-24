# Wave: entry 1562 (2026-12-24)

## 1562. compaction proactiveness is a 0-100 sysctl defaulting to 20: the kernel exposes the tradeoff between background work and allocation latency directly — kernel developer documentation — https://nitingupta.dev/post/proactive-compaction/
- Grade: A (kernel-author documentation)
- Bucket: fragmentation. The compaction knob's semantics from its author: per-node kcompactd threads score fragmentation periodically and compact when the score crosses a threshold derived from vm.compaction_proactiveness — 0 disables, 100 compacts aggressively. Default 20 is a conservative compromise. Direct corroboration of the amdmem-adjacent evidence: this knob is the control point for the compaction-stall pathology, with measurable magnitude both ways.
