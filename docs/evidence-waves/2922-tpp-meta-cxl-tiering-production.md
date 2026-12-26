# Wave: entry 2922 (2026-12-26)

## 2922. meta production memory tiering: lightweight access-frequency-based page placement to slower tiers works because datacenter memory usage is heavily skewed — cold pages offloadable — fleet characterization — https://arxiv.org/html/2206.02878v2

- Grade: A (production fleet measurement)
- Bucket: linux-memory. The fleet-scale validation that memory access is heavily skewed: most memory is cold most of the time, so tiering and compression can work — when the workload revisits pages. Contrasts with the single-access failure: tiering value is workload-access-pattern-determined. The same mechanism is production-proven for cache-heavy services and useless for streaming workloads. No universal memory-tiering configuration exists because no universal access pattern exists.
