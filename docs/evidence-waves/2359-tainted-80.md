# Wave: entry 2359 (2026-12-25)

## 2359. 80 percent of user hugepage blocks are tainted by kernel pages — most by fewer than 10 percent occupancy: one unmovable kernel page poisons an entire 2mb block — measurement — https://dl.acm.org/doi/pdf/10.1145/2967360.2967371
- Grade: A (peer-reviewed measurement)
- Bucket: memory-management. The fragmentation mechanism precisely quantified: kernel anti-fragmentation fails structurally over time — kernel pages scatter through user blocks in tiny numbers but poison them entirely for hugepage use. The poisoning is asymmetric: a handful of unmovable pages destroys megabytes of contiguous capacity. Explains why fragmentation develops inevitably on long-running systems regardless of workload care — it's a kernel-structure artifact.
