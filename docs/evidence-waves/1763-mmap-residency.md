# Wave: entry 1763 (2026-12-25)

## 1763. mmap inference working sets measured at 500mb to 3gb per phase with predominantly sequential scans: the bottleneck is dram residency not io interface — smartphone ftrace analysis — https://doi.org/10.1109/icaiic68212.2026.11454159
- Grade: A- (peer-reviewed kernel-level tracing)
- Bucket: io-loading. Kernel-level truth about mmap inference: storage activity is invisible at the syscall level, but ftrace shows continuous large scans throughout execution — the working set is the model, not a small hot subset. Page eviction equals repeated major faults equals degraded latency: residency is THE variable, corroborating the mmap-collapse advisory from the mobile side with tracer-grade evidence.
