# Wave: entry 1665 (2026-12-24)

## 1665. memory.high throttle mechanics measured: quadratic sleep penalty reaching the 2 second cap at 17.7 percent overage, and operation latency jumping from 0.5ms to 336ms — 672x — across the boundary — cgroup measurement — https://devops-daily.com/posts/cgroup-v2-memory-high-vs-memory-max-measured
- Grade: A- (controlled kernel measurement)
- Bucket: cgroups. The soft memory limit is a latency cliff with exact arithmetic: sleep time is quadratic in overage (64000·o² ms per charge batch), capped at 2 seconds, and measured operation latency degrades 672x across the boundary. memory.high does not kill — it strangles. Latency-critical inference in a memory.high-capped cgroup degrades gradually then catastrophically, and the throttle is silent: no OOM, no error, just sleep. Complements the memory-cap detection: the cap type determines the failure mode.
