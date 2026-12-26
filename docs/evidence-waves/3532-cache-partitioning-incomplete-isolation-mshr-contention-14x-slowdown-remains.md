# Wave: entry 3532 (2026-12-26)

## 3532. cache partitioning does not eliminate interference: tasks suffer up to 14x slowdown even when accessing only their dedicated partition because miss-status-holding-register contention persists below the cache level — measurement — http://www.ittc.ku.edu/~heechul/papers/cachepart-ospert15.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: cpu-inference. The isolation ceiling documented: memory-system interference lives below the cache in shared miss-handling machinery — partitioning addresses eviction but not bandwidth or queueing. Without partitioning slowdowns reach 103x. Interference mitigation is partial by construction on shared hardware: quietness remains the reliable protection.
