# Wave: entry 1561 (2026-12-24)

## 1561. proactive compaction cuts hugepage allocation p95 latency from 33.8ms to 429 microseconds: 98 percent of fragmented memory becomes allocatable — kernel measurement — https://github.com/torvalds/linux/commit/facdaa917c4d5a376d09d25865f5a863f906234a
- Grade: A (kernel-upstream controlled measurement)
- Bucket: fragmentation. The vm.compaction_proactiveness value measured at its introduction: on a fragmented 1TB system, vanilla kernel hugepage allocations cost 8-34ms (p5-p95) hitting direct compaction; with proactive compaction at default 20, the same allocations cost 2-5us with p95 at 429us. Two orders of magnitude latency reduction — explaining both why the compaction knob matters and why the stalls are catastrophic when compaction hits the synchronous path.
