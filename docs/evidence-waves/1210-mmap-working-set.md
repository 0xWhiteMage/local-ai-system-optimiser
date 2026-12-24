# Wave: entry 1210 (2026-12-24)

## 1210. mmap model execution working sets 500mb-3gb+; dram capacity for page cache is the bottleneck not io interface — hidden io study — https://doi.org/10.1109/icaiic68212.2026.11454159
- Grade: A (peer-reviewed, kernel-level ftrace measurement across four workload classes)
- Bucket: mmap-memory. ftrace-based measurement of mmap inference: execution continuously performs large predominantly-sequential scans with effective working sets of 500MB to 3GB+ — the bottleneck is DRAM available to hold model pages in the page cache, not the I/O interface. Eviction causes repeated major faults and degraded latency: memory-aware deployment matters more than storage tuning for mmap inference.
