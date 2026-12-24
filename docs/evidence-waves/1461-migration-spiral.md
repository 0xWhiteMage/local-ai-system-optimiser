# Wave: entry 1461 (2026-12-24)

## 1461. hugepage promotion via migration becomes counterproductive as fragmentation grows: the recovery cost dominates the benefit — hugepage utility analysis — https://dl.acm.org/doi/epdf/10.1145/3173162.3173203
- Grade: A (peer-reviewed)
- Bucket: fragmentation. The hugepage death spiral mechanism: fragmentation-via-pollution makes migration-based promotion increasingly expensive until the cost of recovering contiguity exceeds the hugepage benefit itself. Systems that rely on compaction to maintain hugepage availability are fighting a losing battle as fragmentation accumulates — corroborates the kernel-documented compaction-latency-spike acknowledgment.
