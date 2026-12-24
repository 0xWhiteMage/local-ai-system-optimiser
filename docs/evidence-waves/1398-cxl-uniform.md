# Wave: entry 1398 (2026-12-24)

## 1398. linux cxl demotion spreads pages uniformly across devices rather than consolidating: no energy-proportional placement — migration tracing study — https://dms.cs.ucy.ac.cy/op/op.Download.php?documentid=18636&version=2
- Grade: B+ (kernel-instrumented migration tracing)
- Bucket: memory-tiering. Kernel demotion policy traced: pages demote to CXL devices in near-perfect 1:1 ratios — the kernel spreads cold pages across all devices uniformly rather than consolidating so idle devices could power down. Memory placement policy is utilitarian not energy-aware: a consolidation opportunity the kernel does not currently exploit.
