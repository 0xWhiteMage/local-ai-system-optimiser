# Wave: entry 3037 (2026-12-26)

## 3037. mmap-based on-device inference performs large sequential weight scans each phase with working sets of 500mb to over 3gb: the bottleneck is dram available for page cache, not the io interface — kernel tracing measurement — https://doi.org/10.1109/icaiic68212.2026.11454159

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The mmap eviction-thrash mechanism quantified on mobile: inference re-reads weights continually, so evicted pages mean repeated major faults — sustained performance requires keeping weights resident. Replicates the mmap memory cliff: usable memory headroom below the model working set degrades decode nonlinearly. Memory capacity planning is the dominant on-device inference decision.
