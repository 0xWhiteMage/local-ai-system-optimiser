# Wave: entry 1987 (2026-12-25)

## 1987. proactive compaction is a single sysctl tunable with bounded semantics: proactiveness 0-100 governs background compaction aggressiveness, default 20 — kernel design documentation — https://lwn.net/Articles/817905/
- Grade: A- (kernel patch documentation, upstream feature)
- Bucket: memory-fragmentation. The kernel-native compaction control documented: a single bounded tunable with defined semantics, using existing kcompactd threads, with back-off conditions. This is the vendor-sanctioned interface for the compaction problem — unlike manual echo-to-trigger hacks. Candidate consideration: hardware-independent, reversible, bounded, upstream. But the tradeoff shape (background cpu versus allocation latency) is workload-dependent, keeping it experimental-tier if ever integrated.
