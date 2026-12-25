# Wave: entry 2179 (2026-12-25)

## 2179. mmap performance collapses when page cache fills: throughput drops to nearly zero for seconds during eviction storms then recovers to half — three distinct phases measured — vldb negative result — https://www.vldb.org/cidrdb/papers/2022/p13-crotty.pdf
- Grade: A (peer-reviewed negative measurement)
- Bucket: memory-management. The mmap-at-scale pathology beyond model loading: eviction is not gradual — it's a cliff with multi-second near-zero throughput while the kernel flushes. Explains the loading step-function independently replicated in databases. The kernel's eviction machinery runs in the faulting thread: random-access mmap workloads pay synchronous eviction storms they cannot control. Direct io stable throughout.
