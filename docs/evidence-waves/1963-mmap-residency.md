# Wave: entry 1963 (2026-12-25)

## 1963. mmap inference bottleneck is dram capacity for page-cache residency not the io interface: eviction causes repeated major faults with working sets 500mb-3gb per phase — kernel-level ftrace measurement — https://doi.org/10.1109/icaiic68212.2026.11454159
- Grade: A- (kernel-level tracing measurement)
- Bucket: memory-management. The mmap performance model confirmed at kernel level: what matters is keeping model pages resident — every eviction is a future major fault in the decode path. The io interface choice is secondary to dram capacity. Directly supports the project's memory-headroom-first posture: mmap-based inference performance is a residency question, and residency is capacity planning.
