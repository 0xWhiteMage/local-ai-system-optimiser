# Wave: entry 1657 (2026-12-24)

## 1657. swap readahead is wrong for compressed memory: production zswap deployments disable page-cluster because compressed objects lack the sequential layout that makes disk readahead profitable — zswap boost analysis — https://doi.org/10.1145/3828523.3857053
- Grade: A (peer-reviewed production measurement)
- Bucket: memory-management. Another default inversion for compressed tiers: disk-swap readahead amortizes I/O over neighboring entries, but compressed in-memory objects have no such locality — speculative decompression adds cost without benefit. Production zswap fleets run page-cluster=0. The kernel defaults assume disk geometry that compressed memory does not have — validating that zram/zswap tuning is genuinely workload-and-tier-dependent.
