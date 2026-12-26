# Wave: entry 3698 (2026-12-26)

## 3698. radix attention achieves 38.7 percent kv hit rate versus 4.1 percent for paged attention on prefix-rich traces while goodput varies 2.5x across engines on identical traces: cache strategy value is workload-dependent — measurement — https://arxiv.org/abs/2611.05991

- Grade: B+ (controlled measurement production traces)
- Bucket: kv-cache. The cache-architecture workload dependence quantified: tree-structured reuse tracking pays 10x on shared-prefix workloads but nothing where reuse is absent — the correct cache architecture depends on traffic composition. Chunk size 1024 sits near the pareto frontier across all traces. Engine comparison requires workload specification.
