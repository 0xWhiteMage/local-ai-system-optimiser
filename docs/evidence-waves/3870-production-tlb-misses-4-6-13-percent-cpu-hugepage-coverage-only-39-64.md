# Wave: entry 3870 (2026-12-26)

## 3870. page table walks consume 4.6-13.1 percent of cpu cycles in google production applications while hugepage coverage reaches only 39-64 percent: translation overhead is first-order — measurement — https://dl.acm.org/doi/10.1145/3828161.3857872

- Grade: A+ (production fleet measurement)
- Bucket: thp. The positive-thp evidence at warehouse scale: tlb misses are a major cpu consumer in production and hugepages are the direct remedy — yet coverage is partial because fragmentation limits formation. The benefit is real but conditional on contiguity which production memory often lacks. thp remains workload-and-state-dependent: the upside is large where formation succeeds.
