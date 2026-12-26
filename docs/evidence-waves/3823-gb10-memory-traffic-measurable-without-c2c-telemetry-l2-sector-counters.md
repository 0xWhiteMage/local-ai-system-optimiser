# Wave: entry 3823 (2026-12-26)

## 3823. gb10 gpu memory traffic is measurable live through five l2 sector counters sampled externally every 10ms with 0.005-0.28 percent agreement on known transfers: observability exists despite missing c2c telemetry — measurement — https://arxiv.org/abs/2611.29915

- Grade: A- (measurement methodology validation)
- Bucket: measurement. GB10-specific observability evidence: every gpu access missing l2 crosses c2c to lpddr5x and no counter exposes it directly — but pm sampling reconstructs it accurately without attaching to the workload. The unified-memory bandwidth budget is measurable in production. Enables evidence-driven gb10 tuning.
