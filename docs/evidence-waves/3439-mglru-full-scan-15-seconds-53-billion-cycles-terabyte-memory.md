# Wave: entry 3439 (2026-12-26)

## 3439. a single mglru scan of a terabyte-scale address space takes 14.6 seconds and 53 billion cpu cycles: memory access tracking itself is a significant consumer at scale — measurement — https://www.usenix.org/system/files/atc24-nair.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The memory-management overhead quantified at scale: even the modern multigenerational lru spends meaningful cpu discovering what memory is cold — observability is not free. Scan cost grows with memory size while benefit depends on workload. Kernel bookkeeping is a real tax on large-memory systems.
