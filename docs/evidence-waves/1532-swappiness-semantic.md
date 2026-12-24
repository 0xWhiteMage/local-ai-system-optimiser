# Wave: entry 1532 (2026-12-24)

## 1532. swappiness semantics are io-cost ratios not swap-aversion: values beyond 100 are correct when swap is faster than the filesystem — kernel-official documentation — https://docs.kernel.org/admin-guide/sysctl/vm.html
- Grade: A (kernel-official documentation)
- Bucket: kernel-tunables. Swappiness documented properly: it's the relative IO cost of swapping versus filesystem paging — 100 means equal cost, and values BEYOND 100 are explicitly correct for zram/zswap setups (133 when swap IO is 2x faster than filesystem IO). The universal tuning-advice 'set swappiness low' inverts when swap lives in compressed memory: fast swap should be preferred over filesystem refaults.
