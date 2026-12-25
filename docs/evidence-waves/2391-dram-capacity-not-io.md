# Wave: entry 2391 (2026-12-25)

## 2391. mmap model loading bottleneck is dram page-cache capacity not io interface: eviction causes repeated major faults and degraded latency — kernel-traced measurement — https://doi.org/10.1109/icaiic68212.2026.11454159
- Grade: A- (kernel-level tracing measurement)
- Bucket: memory-management. The mmap-model-loading mechanism nailed with ftrace: workloads re-scan 500mb-3gb of weights per inference phase, so page eviction means re-faulting from disk every phase. The bottleneck is keeping pages resident — dram capacity, not storage speed. Directly supports the mmap-loading-cost evidence and the capacity-first posture: the os caching decision is the performance decision for mmap inference.
