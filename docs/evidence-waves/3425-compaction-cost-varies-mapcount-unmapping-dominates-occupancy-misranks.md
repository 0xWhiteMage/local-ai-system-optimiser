# Wave: entry 3425 (2026-12-26)

## 3425. compaction latency for identical occupancy varies with page mapcount from sub-millisecond to over 2 milliseconds because unmapping examines every mapping: occupancy-only cost ranking misorders blocks — measurement — https://arxiv.org/abs/2612.26051

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The compaction cost structure dissected: shared pages cost more to migrate than occupied ones — the kernel's occupancy-based ranking is wrong by design. Explains compaction stall variance: cost depends on page sharing structure invisible to the policy. Memory management heuristics are measurably misinformed.
