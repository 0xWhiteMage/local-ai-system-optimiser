# Wave: entry 2088 (2026-12-25)

## 2088. kernel memory placement pins fragmentation structurally: minimizing tainted pageblocks necessary but not sufficient — compaction cannot fully restore hugepage availability — controlled analysis — https://dl.acm.org/doi/pdf/10.1145/2967360.2967371
- Grade: A- (controlled kernel analysis)
- Bucket: memory-fragmentation. Why compaction is a losing battle documented: kernel allocations spread through memory pin the fragmentation structure in place — compaction can only rearrange movable pages around immovable kernel memory. Proactive compaction helps at the margins but the fragmentation ceiling is structural. Explains why hugepage availability decays with uptime regardless of compaction tuning — supports the fragmentation-awareness detection rather than tuning.
