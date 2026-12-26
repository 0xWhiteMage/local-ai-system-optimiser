# Wave: entry 2826 (2026-12-26)

## 2826. cpu limits produce worse latency than the same utilization without limits: applying limits to even one pod degrades it — resource control rethinking measurement — https://arxiv.org/abs/2510.10747

- Grade: B+ (measurement)
- Bucket: linux-cpu. The counterintuitive container result: identical cpu utilization has different latency depending on whether a quota enforces it — the enforcement mechanism itself is the cost, not the reduced cpu. Throttling slices time into periods whose boundaries interact with request timing. Resource control is not free even when the limit never binds.
