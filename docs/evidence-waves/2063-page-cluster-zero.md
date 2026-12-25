# Wave: entry 2063 (2026-12-25)

## 2063. page-cluster zero correct for compressed swap: disk-swap readahead amortization logic inverts for in-memory compressed objects — kernel analysis — https://doi.org/10.1145/3828523.3857053
- Grade: A- (controlled kernel measurement)
- Bucket: memory-compression. A small sharp configuration correction: swap readahead exists for disk seek amortization — for zram/zswap it reads useless neighbors, pure cost. When compressed swap is in use, page-cluster should be 0. Kernel-default-wrong-for-the-configuration evidence; but note this is swap configuration — the project holds swap tuning read-only, correctly, since the whole compressed-swap tradeoff is workload-dependent.
