# Wave: entry 1828 (2026-12-25)

## 1828. model loading is 92 percent of startup latency in production serving measurements — and mmap hides it: storage activity invisible at syscall level, working sets 500mb-3gb+, page cache residency not io interface is the bottleneck — mmap io characterization — https://doi.org/10.1109/icaiic68212.2026.11454159
- Grade: A- (kernel-level tracing measurement)
- Bucket: io-storage. Two convergent facts: startup is dominated by loading, and the dominant variable is whether dram can hold the pages — not the io path. mmap-based execution re-scans large sequential weight regions at each inference phase, so eviction means repeated major faults mid-inference. The operational conclusion validates the page-cache-capacity evidence: memory sizing for inference IS model residency sizing, and interfaces matter second.
