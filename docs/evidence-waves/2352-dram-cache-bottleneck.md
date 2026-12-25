# Wave: entry 2352 (2026-12-25)

## 2352. mmap model access performs large sequential scans invisible to syscall tracing: working sets 500mb-3gb — dram capacity for page cache is the primary bottleneck not io interface — kernel tracing — https://doi.org/10.1109/icaiic68212.2026.11454159
- Grade: A- (kernel-level tracing measurement)
- Bucket: memory-management. Direct kernel-level confirmation of the inference memory model: resident page cache is the whole game — eviction causes repeated major faults and degraded latency. The bottleneck is dram capacity for caching, not interface speed. Validates the capacity-first posture: memory headroom for page cache is inference performance, matching earlier map_populate and lru-inversion evidence.
