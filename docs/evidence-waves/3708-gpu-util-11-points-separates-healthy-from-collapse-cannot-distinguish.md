# Wave: entry 3708 (2026-12-26)

## 3708. gpu utilization rises only 88.6 to 99.2 percent across the transition from healthy zero-queue to 86 waiting requests with preemption: the metric cannot separate sustainable throughput from collapse — measurement — https://doi.org/10.60087/jaigs.v10i01.514

- Grade: B+ (controlled measurement)
- Bucket: serving. The utilization metric blindness quantified: an 11-point change spans the entire range from healthy to severely overloaded because the counter reports kernel residency not queued work — autoscaling on utilization is structurally broken. Vram stays fixed at 91.8 percent across all phases. Engine telemetry is the only honest capacity signal.
