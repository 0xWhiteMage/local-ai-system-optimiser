# Wave: entry 4750 (2026-12-26)

## 4750. production workloads rarely exceed 60 percent memory bandwidth utilization because further increase causes exponential memory latency growth making the usable bandwidth ceiling latency-determined well below physical peak — fleet measurement — https://arxiv.org/abs/2303.08396

- Grade: A+ (hyperscaler fleet measurement)
- Bucket: linux-memory. The bandwidth ceiling is soft: latency blows up exponentially past 60% utilization making physical peak bandwidth unreachable in practice — soft ceiling at 60%. latency-determined. headroom is mandatory.
