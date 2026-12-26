# Wave: entry 2710 (2026-12-26)

## 2710. kubernetes p99 spikes without oom diagnosed to cgroup memory.high throttling with psi: sustained some avg10 above a few percent correlates with p99 climbing — operational diagnosis — https://www.michal-drozd.com/en/blog/cgroup-v2-memory-high-psi-kubernetes/

- Grade: C+ (operational diagnosis)
- Bucket: containers. Independent replication of the memory.high throttle mechanism the doctor detects: latency degrades continuously below the kill threshold — no OOM event, no crash, just p99 climbing in proportion to reclaim throttling. The operator-visible symptom (latency regression with clean event logs) is exactly why detection must measure stall rather than events. Validates the hierarchical ancestor-cap walking shipped in PR 1293.
