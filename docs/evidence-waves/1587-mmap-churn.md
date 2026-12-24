# Wave: entry 1587 (2026-12-24)

## 1587. address-space design bottlenecks remain a decade later: concurrent skiplist work shows mmap and munmap still serialize under coarse locking in practice — 2025 analysis — https://doi.org/10.1145/3731569.3764807
- Grade: A- (peer-reviewed recent)
- Bucket: kernel-scaling. Fifteen years after the wall was measured, mmap/munmap still serialize in production kernels — per-VMA locks cover faults but not structural mutations. Applications that map and unmap frequently (model swapping, dynamic loading, memory-mapped KV offload) pay serialization that no amount of tuning avoids. Design for stable long-lived mappings rather than churn.
