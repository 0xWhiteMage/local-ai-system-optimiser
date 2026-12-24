# Wave: entry 1333 (2026-12-24)

## 1333. cfs throttle counters lie about severity: nr_throttled constant while latency varies 10x; cpu.max.burst eliminates stalls restoring p99 65.8 to 6.8ms — controlled measurement — https://knowsys.tech/blog/throttled-at-forty-percent
- Grade: A- (controlled interleaved measurement, median-of-5)
- Bucket: cfs-throttle. CFS-throttle mechanics measured precisely: nr_throttled barely moves while p99 latency swings 10x — the counter measures periods-affected not stall-severity, so dashboards under-report the damage. cpu.max.burst eliminates throttling entirely for bursty workloads (p99 65.8→6.8ms) by allowing genuine idle-period credit. Quota design is about burst shape, not average utilisation: a service at 40% average CPU can still be continuously throttled.
