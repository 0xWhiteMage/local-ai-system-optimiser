# Wave: entry 2263 (2026-12-25)

## 2263. large pages can degrade performance on numa systems: imbalance across memory controllers and reduced access locality — atc14 measurement — https://files.usenix.org/s3fs-public/cdn/atc14-paper-gaud.pdf
- Grade: A (peer-reviewed)
- Bucket: memory-management. The hugepage-numa interaction documented at source: large pages concentrate memory-controller load and resist rebalancing — the placement granularity coarsens. Thp benefits are numa-configuration-dependent: another mechanism making hugepages hardware-dependent. Page placement and page size interact, so neither can be optimized independently.
