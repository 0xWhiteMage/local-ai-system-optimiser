# Wave: entry 1525 (2026-12-24)

## 1525. timer tick frequency trades responsiveness against io performance: fsync throughput improves as the tick interval lengthens — timer-frequency measurement — https://dl.acm.org/doi/pdf/10.1145/3019612.3019739
- Grade: B+ (controlled physical measurement)
- Bucket: kernel-config. The kernel timer is a measurable performance knob: IO performance on fsync workloads improves as tick interval increases — fewer interrupts, less context-switch overhead. HZ choice is compile-time load-bearing config that most distributions never revisit: 250Hz default is a compromise embedding responsiveness assumptions servers may not share.
