# Wave: entry 3111 (2026-12-26)

## 3111. compacting one 2mb pageblock costs sub-millisecond to 1.5ms depending on occupancy: fragmentation state determines the direct compaction stall magnitude — kernel instrumentation — https://arxiv.org/abs/2612.26051

- Grade: A- (peer-reviewed kernel measurement)
- Bucket: linux-memory. The compaction-stall variance mechanized: evacuation cost scales with how full the block is and how spread the references — the same thp fault is cheap on fresh memory and expensive on aged memory. Validates the fragmentation-state dependency of thp harm: the thp debate is unresolvable without knowing system memory age. Static compaction policy accepts whatever latency the current fragmentation state imposes.
