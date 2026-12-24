# Wave: entry 1560 (2026-12-24)

## 1560. gpu memory errors concentrate extreme-ly: one gpu accounted for 73 percent of all page-retirement failures on summit's 27,648 gpus — and applications can induce them — summit case study — https://dl.acm.org/doi/fullHtml/10.1145/3650200.3656615
- Grade: A (fleet-scale supercomputer telemetry)
- Bucket: reliability. Error concentration is extreme: a tiny fraction of GPUs carry most memory errors — one GPU had 73% of 35,791 PRFs, and those were induced by an application repeatedly accessing a retiring page. Memory reliability is a per-device property with manufacturing variance, not a fleet-uniform rate — and workload behavior participates in error generation.
