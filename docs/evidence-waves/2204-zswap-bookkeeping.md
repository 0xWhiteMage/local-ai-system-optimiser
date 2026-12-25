# Wave: entry 2204 (2026-12-25)

## 2204. 40 percent of zswap swap-in cpu is bookkeeping not decompression: disk-oriented indexing retained in memory-only paths — implementation artifact measurement — https://dl.acm.org/doi/full/10.1145/3828523.3857053
- Grade: A- (implementation-instrumented measurement)
- Bucket: memory-management. Even compression's costs are partly artifacts: the swap machinery carries disk-era data structures into compressed-memory paths. The measured zswap overhead is not intrinsic to compression — nearly half is implementation debt. Cost-benefit analyses of kernel features must separate intrinsic from implementation costs; kernels carry legacy structure into new uses.
