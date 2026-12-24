# Wave: entry 1537 (2026-12-24)

## 1537. kernel preemption model is a compile-time choice embedded in distribution kernels: desktop and server builds differ in preemption and timer frequency — kernel configuration analysis — https://www.researchgate.net/publication/4230105_A_measurement-based_analysis_of_the_responsiveness_of_the_Linux_kernel
- Grade: B+ (measurement-based analysis)
- Bucket: kernel-config. The kernel you run embeds workload assumptions chosen at compile time: preemption model, timer frequency, and memory-management options are baked into distribution kernels differently. Two systems both 'running Linux' may have materially different scheduling behavior from build configuration alone. Kernel build config is part of the hardware-platform variance that makes cross-system measurement replication hard.
