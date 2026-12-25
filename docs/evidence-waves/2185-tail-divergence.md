# Wave: entry 2185 (2026-12-25)

## 2185. tail latency degrades nonlinearly with utilization and averages hide everything: mean latency flat while p99 diverges 3-3.8x past deadline at high load — queueing measurement — https://doi.org/10.1016/j.sysarc.2026.104017
- Grade: A- (controlled measurement)
- Bucket: serving-config. The mean-versus-tail divergence quantified: monitoring mean latency is monitoring nothing — tails inflate 3x+ while means move 60 percent. Capacity decisions on mean latency oversubscribe exactly when it matters. Utilization-driven autoscaling is reactive by design; queue formation is the leading indicator, not the average.
