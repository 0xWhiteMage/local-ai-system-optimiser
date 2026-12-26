# Wave: entry 3930 (2026-12-26)

## 3930. up to 40 percent of page fault time is spent zeroing memory and fragmented systems are significantly worse for all workloads: memory initialization is a first-order kernel cost — measurement — https://www.usenix.org/system/files/atc22-mansi.pdf

- Grade: A (usenix atc measurement)
- Bucket: linux-memory. The page-fault cost decomposition instrumented: zeroing dominates soft fault time meaning memory allocation cost is memory-initialization cost — applications allocating frequently pay memory bandwidth inside the kernel. Fragmentation degrades every workload class measured. Fault cost is state-dependent.
