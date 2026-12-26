# Wave: entry 3098 (2026-12-26)

## 3098. gb10 memory bandwidth depends on allocation path not the dram: 233 gb/s driver-allocated, 213-219 pinned, 161-168 pageable or managed — gpu address translation sets the rate — target hardware microbenchmark — https://arxiv.org/abs/2612.15161

- Grade: B+ (measured on target GB10 hardware)
- Bucket: gb10-cluster. The unified-memory bandwidth stratification measured: identical physical dram delivers 40 percent different bandwidth depending on how memory was allocated — the unified memory advantage is conditional on allocation mechanics. Explains cross-operator variance in gb10 bandwidth reports: everyone measures the same dram through different allocation paths. Deployment memory allocation is a bandwidth decision on this hardware.
