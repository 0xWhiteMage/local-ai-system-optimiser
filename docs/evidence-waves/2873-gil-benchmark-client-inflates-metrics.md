# Wave: entry 2873 (2026-12-26)

## 2873. benchmark clients themselves inflate ttft and tpot at scale: python gil single-process asyncio architecture creates client-side queuing bottleneck modeled as m/g/1 — production measurement bias quantified — https://arxiv.org/html/2605.24217v2

- Grade: A- (measurement methodology analysis)
- Bucket: measurement-methodology. The observer effect quantified for serving benchmarks: the standard benchmarking utilities become the bottleneck at high concurrency — measured latency inflates through client-side queuing, not server behavior. High-concurrency serving numbers in the literature partly measure python. Multi-process client architectures are required before production-scale claims mean anything.
