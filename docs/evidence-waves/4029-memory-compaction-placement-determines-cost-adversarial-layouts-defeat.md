# Wave: entry 4029 (2026-12-26)

## 4029. memory compaction cost depends on page placement: adversarial fragmentation layouts defeat compaction algorithms making fragmentation recovery layout-dependent not uniform — measurement — https://arxiv.org/abs/2612.26051

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The compaction layout sensitivity quantified: whether compaction can recover contiguity depends on where unmovable pages landed making fragmentation severity a spatial not just volumetric property — fragmentation is a geometry problem. Memory layout determines recoverability. Compaction is placement-bound.
