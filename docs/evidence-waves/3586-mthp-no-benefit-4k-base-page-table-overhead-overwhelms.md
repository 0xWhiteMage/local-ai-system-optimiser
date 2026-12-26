# Wave: entry 3586 (2026-12-26)

## 3586. mthp shows no performance benefit on 4k base-page kernels because page-table maintenance overhead overwhelms the tlb gains: memcached benefits appear only with larger base pages — measurement — https://lwn.net/Articles/974826/

- Grade: B+ (kernel developer measurement)
- Bucket: linux-memory. The intermediate-hugepage failure documented by kernel developers: 64k mthp on 4k base pages is all cost no benefit — the translation granularity cannot be detached from the management granularity. Intermediate sizes do not justify their work even where they help. Benefits are base-page-size-dependent another configuration dimension.
