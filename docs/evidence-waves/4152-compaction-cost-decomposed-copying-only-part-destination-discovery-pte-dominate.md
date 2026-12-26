# Wave: entry 4152 (2026-12-26)

## 4152. compaction latency rises sub-ms to 1.5ms with occupancy and copying accounts for only part of the total: destination discovery and pte manipulation consume substantial time making compaction cost structural — measurement — https://arxiv.org/abs/2612.26051

- Grade: A- (controlled kernel measurement)
- Bucket: linux-memory. The compaction cost decomposition documented: data copying is not the dominant cost making compaction latency dependent on memory layout not just data volume — kernel memory maintenance cost is structural. Compaction is bookkeeping. Copying is the minority cost.
