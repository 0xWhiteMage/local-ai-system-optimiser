# Wave: entry 3297 (2026-12-26)

## 3297. cadvisor instances polling memory statistics at millisecond intervals create enough rstat lock contention to cause production overload: the monitoring itself becomes the load — production measurement — https://lists.openwall.net/linux-kernel/2025/07/21/716

- Grade: B+ (production measurement)
- Bucket: measurement. The observer-effect production incident documented: shared servers accumulate independent monitoring agents per tenant — each hammering cgroup statistics creates system-wide contention. Memory-statistics reading is not free at scale: kernel accounting infrastructure serializes. Monitoring design must account for multiplicative observers on shared infrastructure.
