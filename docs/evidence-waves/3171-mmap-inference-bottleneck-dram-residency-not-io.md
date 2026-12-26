# Wave: entry 3171 (2026-12-26)

## 3171. kernel-level tracing of mmap inference shows the bottleneck is dram available for page-cache residency, not the io interface: eviction causes repeated major faults scanning 500mb-3gb working sets — measurement — https://doi.org/10.1109/icaiic68212.2026.11454159

- Grade: A- (peer-reviewed measurement)
- Bucket: memory-internals. The mmap residency requirement quantified with kernel tracing: model access is large sequential scans per phase — performance depends on keeping weights resident, making free memory the operative inference resource on mmap-based deployments. Explains the memory-cliff mechanics precisely: each eviction event converts to a future major-fault stall. Validates headroom-first memory design.
