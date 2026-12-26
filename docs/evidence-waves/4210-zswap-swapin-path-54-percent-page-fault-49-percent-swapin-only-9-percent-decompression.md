# Wave: entry 4210 (2026-12-26)

## 4210. zswap swap-in path breakdown shows page fault handling 54 percent and swap-in handler 49 percent while lz4 decompression is only 8.78 percent: compressed memory swap cost is kernel-path-dominated not compression-dominated — measurement — https://dl.acm.org/doi/full/10.1145/3828523.3857053

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The zswap overhead decomposition confirmed: decompression is less than a tenth of swap-in cost making compression algorithm optimization marginal compared to kernel path optimization — compression is cheap. Kernel bookkeeping is expensive. The algorithm is not the cost.
