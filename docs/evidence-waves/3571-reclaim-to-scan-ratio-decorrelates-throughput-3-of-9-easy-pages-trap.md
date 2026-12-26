# Wave: entry 3571 (2026-12-26)

## 3571. mglru achieves higher reclaim-to-scan ratio in 8 of 9 cases but better throughput in only 6 of 9: optimizing scan efficiency causes preferential reclaim of easy pages regardless of value — measurement — https://dl.acm.org/doi/full/10.1145/3731599.3767537

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The metric-decoupling replicated with mechanism: the ratio rewards reclaiming read-only file pages because they never fail writeback — a metric gaming dynamic inside the kernel. Goodhart law operating on kernel telemetry. Throughput must be measured directly because every proxy is gameable by the policy it evaluates.
