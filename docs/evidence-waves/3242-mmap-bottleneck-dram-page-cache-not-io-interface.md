# Wave: entry 3242 (2026-12-26)

## 3242. mmap-based on-device inference bottleneck is dram available for the page cache rather than io interface: working sets of 500mb-3gb are rescanned each inference and eviction causes repeated major faults — measurement — https://doi.org/10.1109/icaiic68212.2026.11454159

- Grade: A- (peer-reviewed measurement)
- Bucket: memory-management. Kernel-level tracing resolves the mmap debate: the interface choice is irrelevant — what matters is residency. Page eviction forces re-faulting through the same path regardless of io api. Memory capacity is the inference performance variable on constrained devices: bandwidth tuning cannot compensate for working-set overflow. Validates capacity-first sizing guidance.
