# Wave: entry 1485 (2026-12-24)

## 1485. readahead wastes over 50 percent of flash operations on small-request sequential workloads: prefetch overhead dominates when few requests use the prefetched data — embedded flash measurement — https://doi.org/10.1145/2724942.2724949
- Grade: A- (controlled measurement)
- Bucket: io-path. Readahead's hidden cost: on sequential workloads with few requests per file, over 50% of flash operations are wasted prefetching data never consumed. Prefetching is a bet on future access patterns — when the bet fails the cost is real IO bandwidth. Application-level access-pattern knowledge beats kernel-level speculation: posix_fadvise exists because the kernel's guess is often wrong.
