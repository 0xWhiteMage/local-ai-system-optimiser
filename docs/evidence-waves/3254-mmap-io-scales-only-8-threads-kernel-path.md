# Wave: entry 3254 (2026-12-26)

## 3254. linux memory-mapped io does not scale beyond 8 threads on a 32-core server: synchronization overhead in the fault path caps mmap throughput at a fraction of device capability — measurement — https://usenix.org/system/files/atc20-papagiannis.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The mmap scalability ceiling documented: the kernel fault path itself is the parallel-loading bottleneck — adding threads to mmap model loading hits kernel serialization long before device limits. Explains why parallel mmap loaders underperform: the bottleneck is in-kernel, invisible to userspace. Model-loading parallelism requires kernel-aware design.
