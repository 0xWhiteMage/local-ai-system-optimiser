# Wave: entry 4305 (2026-12-26)

## 4305. memory compaction latency rises from sub-millisecond to 1.5ms as occupancy increases with copying cost scaling linearly: compaction cost is proportional to memory occupation — measurement — https://arxiv.org/abs/2612.26051

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The compaction cost scaling quantified: compaction latency scales with occupancy making memory compaction increasingly expensive as memory fills — compaction cost is occupancy-proportional. More memory more cost. Scaling is linear.
