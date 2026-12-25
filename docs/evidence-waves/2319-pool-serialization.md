# Wave: entry 2319 (2026-12-25)

## 2319. cuda pool concurrency scaling is non-additive: throughput degrades with host-level concurrency even with per-thread pools — global driver constraint — measurement — https://doi.org/10.1109/ipdpsw71298.2026.00026
- Grade: A- (peer-reviewed measurement)
- Bucket: gpu-inference. The allocation-path serialization quantified: driver/os paths serialize regardless of userspace pool partitioning. Memory-management operations are a hidden serialization point in concurrent inference. Matches the mmap_lock-processes-not-threads finding — kernel/driver shared structures serialize even when userspace is careful.
