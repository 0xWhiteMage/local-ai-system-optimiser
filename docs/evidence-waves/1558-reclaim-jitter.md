# Wave: entry 1558 (2026-12-24)

## 1558. page reclaim jitter degrades hpc applications through fault storms and core migration: proactive bulk reclaim reduces frequency and impact — jitter analysis — https://link.springer.com/article/10.1007/s11227-016-1703-1
- Grade: A- (peer-reviewed empirical analysis)
- Bucket: memory-pressure. Reclaim jitter mechanism: when kernel reclaim threads fire frequently, applications suffer both the threads' resource consumption AND increased faults plus cross-core migration. Burst-IO workloads (consuming memory rapidly) trigger reclaim storms predictably. Model loading is exactly such a burst: the memory-pressure wave after a big load is a kernel-level phenomenon with measurable jitter cost.
