# Wave: entry 4343 (2026-12-26)

## 4343. huge pages comprise 84-86 percent of large contiguous allocations in memcached and xz while redis uses almost 100 percent of large allocations for unix socket buffers: contiguity demand is application-specific not generic — measurement — https://arxiv.org/abs/2401.03523

- Grade: A- (fleet measurement, 248 machines)
- Bucket: linux-memory. The contiguity demand documented: contiguous memory usage is dominated by application-specific single use cases making fragmentation impact workload-dependent — contiguity is specific. Usage varies by application. Fragmentation hits differently.
