# Wave: entry 2661 (2026-12-25)

## 2661. mmap based llm execution bottleneck is dram available for page cache not io interface: working sets 500mb-3gb scanned per inference phase — ftrace measurement on device — https://doi.org/10.1109/icaiic68212.2026.11454159
- Grade: A- (peer-reviewed measurement)
- Bucket: memory-management. Kernel level tracing of mmap inference: storage activity invisible at syscall level requires kernel tracing to even see — measurement methodology matters for mmap workloads. The bottleneck conclusion: dram capacity for page cache determines sustained performance, eviction causes repeated major faults. Validates memory capacity emphasis over io optimization for model inference.
