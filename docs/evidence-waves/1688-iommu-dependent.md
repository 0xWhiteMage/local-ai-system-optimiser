# Wave: entry 1688 (2026-12-24)

## 1688. iommu performance cost is implementation-dependent: 93-95 percent of no-iommu throughput achievable with proper designs, dynamic mapping costs more — scalable iommu measurement — https://www.cs.tau.ac.il/~mad/publications/atc2015-iommu.pdf
- Grade: A (peer-reviewed ATC)
- Bucket: io-virtualization. The IOMMU performance question has no single answer: unmodified usage patterns pay meaningful overhead, but careful design recovers 93-95% of baseline. Reconciles the apparently contradictory measurements — the IOMMU tax is real for naive buffer management and near-zero for reuse-friendly designs. Yet another implementation-decides-everything result.
