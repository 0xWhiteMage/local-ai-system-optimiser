# Wave: entry 4031 (2026-12-26)

## 4031. oom kill delivery carries long-tailed delays up to 2.7 seconds even at 10 percent memory thresholds: new allocations race ahead of kill completion making thrashing structurally hard to prevent — measurement — https://doi.org/10.1145/3361525.3361534

- Grade: A- (controlled measurement)
- Bucket: oom. The kill latency tail quantified: sigkill-to-release time is long and variable meaning memory freeing lags allocation by seconds — oversubscription management is a race the system often loses. Oom recovery is slow by design. Memory holes deepen during the killing delay. Confirmed negative class.
