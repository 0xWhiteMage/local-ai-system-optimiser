# Wave: entry 4160 (2026-12-26)

## 4160. zswap swap-in latency drops 76 percent from 17.54 to 4.22 microseconds by removing kernel data structure lookups and lock contention: compressed memory swap cost is kernel-overhead-dominated not compression-dominated — measurement — https://doi.org/10.1145/3828523.3857053

- Grade: A- (controlled kernel measurement)
- Bucket: linux-memory. The zswap overhead decomposition documented: most swap-in latency is kernel bookkeeping not decompression making compressed memory performance a kernel-implementation problem — compression cost is small compared to management cost. Kernel overhead dominates. The algorithm is cheap the bookkeeping is expensive.
