# Wave: entry 1892 (2026-12-25)

## 1892. memory.high throttling mechanism measured from kernel internals: allocations sleep with quadratically growing delay, charge always succeeds, no oom ever fires — sleep lengths derive from calculate_high_delay — controlled measurement — https://devops-daily.com/posts/cgroup-v2-memory-high-vs-memory-max-measured
- Grade: A- (controlled measurement with kernel source analysis)
- Bucket: memory-management. Direct validation of the doctor's memory.high detection: the throttle is progressive and silent — workloads degrade quadratically without any signal in logs, exactly the corrupting-influence the detection warns about. memory.max kills loudly; memory.high strangles quietly. The 0.9 throttling factor kubernetes computes means containers hit throttle well before their documented limit.
