# Wave: entry 1116 (2026-12-24)

## 1116. production memory.high stall: co-located workload starves server in mem_cgroup_handle_over_high, psi 100 — bb issue 1334 — https://github.com/get-bb/bb/issues/1334
- Grade: A- (documented production incident with kernel stack evidence)
- Bucket: cgroup-memory. A browser daemon reparented into a service cgroup pushed it over MemoryHigh; every thread including the control plane entered uninterruptible sleep in mem_cgroup_handle_over_high with memory.pressure at 100 — health endpoints dead, one query took 199s. Direct production evidence that memory.high throttling is indiscriminate within a cgroup: the execution plane can starve the control plane.
