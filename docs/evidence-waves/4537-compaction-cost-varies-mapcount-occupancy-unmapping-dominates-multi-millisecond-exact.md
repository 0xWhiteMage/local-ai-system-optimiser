# Wave: entry 4537 (2026-12-26)

## 4537. compaction latency varies from sub-millisecond to over 2 milliseconds depending on mapcount with unmapping dominating cost making compaction cost layout-dependent and unpredictable — measurement — https://arxiv.org/abs/2612.26051

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The compaction cost structure documented: unmapping examines every mapping making densely-mapped blocks expensive regardless of occupancy — unmapping dominates. Mapcount determines. Cost unpredictable.
