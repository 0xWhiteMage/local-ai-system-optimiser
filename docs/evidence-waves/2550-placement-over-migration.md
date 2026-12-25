# Wave: entry 2550 (2026-12-25)

## 2550. cross socket thread placement dominates performance loss for data sharing workloads: even stable placement without migration performs poorly when spread — l3 rfo behavior is the predictor — measurement — https://pradyun.net/static/scheduler_profiling.pdf
- Grade: B+ (controlled measurement)
- Bucket: cpu-scheduling. The placement-over-migration finding: performance loss comes from where threads sit, not how often they move — scheduler migration counting misses the actual cost mechanism. Cache coherence traffic (l3 rfo) predicts placement cost better than hit rates. Threads sharing inference data must be co-socket — hardware-topology-aware placement matters structurally.
