# Wave: entry 4059 (2026-12-26)

## 4059. persistent memory random read latency is 3.5x dram and write bandwidth 6x worse: tiered memory trade-offs are access-pattern-dependent with severe penalties for random write workloads — measurement — https://arxiv.org/abs/1908.06503

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The persistent memory penalty profile quantified: optane latency and write bandwidth penalties are large and access-pattern-dependent making tier placement correctness critical — memory tiering mistakes cost multiples not percentages. Tier penalty is pattern-shaped. Memory heterogeneity has sharp edges.
