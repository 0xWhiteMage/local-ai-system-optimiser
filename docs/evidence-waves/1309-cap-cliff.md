# Wave: entry 1309 (2026-12-24)

## 1309. decode power cap response is flat-then-cliff: throughput constant down to the calibrated cliff then collapses 36 percent — phase-decoupled power control — https://arxiv.org/abs/2609.11133
- Grade: A- (measured production-configuration cap sweeps)
- Bucket: power-capping. Measured decode cap-sweep shape: throughput is flat from uncapped down to a cliff (~430W for a 235B NVFP4 deployment) then collapses -36% at 350W — meaning substantial power savings are free above the cliff and catastrophic below it. The cliff is the minimum-energy-per-token point: power capping must be calibrated per deployment because the cliff position is workload-specific.
