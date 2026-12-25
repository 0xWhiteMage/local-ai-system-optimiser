# Wave: entry 2134 (2026-12-25)

## 2134. kyber read latency targets interact with write workloads: correct configuration requires measuring the device's own p99 — configuration-space exploration — https://doi.org/10.1145/3629527.3651416
- Grade: A- (systematic configuration exploration)
- Bucket: storage-io. The kyber tuning structure mapped: the scheduler's benefit depends on targets set relative to device capability — which varies per device. No universal kyber configuration exists; even the correct tuning process requires per-device measurement. Scheduler tuning is a measurement-workload pair, not a settings recipe.
