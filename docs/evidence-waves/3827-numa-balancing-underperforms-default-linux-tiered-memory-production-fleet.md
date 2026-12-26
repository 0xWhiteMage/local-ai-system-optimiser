# Wave: entry 3827 (2026-12-26)

## 3827. numa balancing underperforms even default linux on tiered-memory production workloads — 82.8 versus 83.5 percent normalized throughput — while scanning overhead and wrong-direction migrations cost more than placement gains — measurement — https://arxiv.org/html/2206.02878v2

- Grade: A- (production fleet measurement)
- Bucket: linux-memory. AutoNUMA negative evidence replicated at fleet scale: automatic migration is workload-class-dependent and frequently net-negative — validates keeping numa read-only advisory. The corrective machinery costs whether or not it helps. Static placement ignorance can beat dynamic wrongness.
