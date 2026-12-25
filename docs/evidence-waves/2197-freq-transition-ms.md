# Wave: entry 2197 (2026-12-25)

## 2197. cpu frequency transitions take up to 1.4 milliseconds with a fixed internal update interval: the delay distribution is uniform 390-1390 microseconds — zen2 measurement — https://arxiv.org/html/2108.00808v2
- Grade: A- (100k-sample measurement)
- Bucket: cpu-power. The frequency-transition timescale measured precisely: millisecond-scale, not microsecond. Combined with governor sampling periods, the dvfs control loop is hopeless for sub-millisecond bursts — reinforcement of the timescale-mismatch evidence with hardware-level numbers. Frequency decisions made during an inference burst resolve after the burst ends.
