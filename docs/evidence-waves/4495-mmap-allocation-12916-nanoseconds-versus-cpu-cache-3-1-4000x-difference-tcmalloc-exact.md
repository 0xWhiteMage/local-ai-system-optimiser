# Wave: entry 4495 (2026-12-26)

## 4495. mmap allocation costs 12916.7 nanoseconds versus 3.1 for cpu cache hits representing 4000x difference making allocation tier the dominant memory performance factor — measurement — https://doi.org/10.1145/3620666.3651350

- Grade: A (warehouse-scale measurement, Google)
- Bucket: linux-memory. The allocation latency hierarchy exact: cache hits are 4000x faster than mmap making allocator design the primary memory performance optimization — allocation spans 4000x. Cache hits 3ns. mmap 13us.
