# Wave: entry 2901 (2026-12-26)

## 2901. proactive compaction design: per-zone scoring weights external fragmentation by zone memory share to avoid wasting time on special zones — kcompactd threads check scores against sysctl-derived threshold — design documentation — https://nitingupta.dev/post/proactive-compaction/

- Grade: A- (kernel design documentation)
- Bucket: linux-memory. The compaction scoring mechanism documented by its author: fragmentation is measured per-zone weighted by memory share — the kernel already computes where compaction is worth doing. The design embodies the measurement-first principle: proactive work happens only where fragmentation arithmetic justifies it. Zone-weighted scoring means uniform compaction pressure across heterogeneous memory is deliberately avoided.
