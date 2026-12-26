# Wave: entry 5931 (2026-12-26)

## 5931. controlled measurement finds huge pages nearly doubling dma bandwidth 13 to 24 gb per second for pinned host memory behind a translating iommu while identity mode shows no difference making iommu translation cost page granularity dependent and thp value conditional on iommu mode — controlled measurement — https://github.com/iamwavecut/ninfer-all/pull/1058

- Grade: B+ (controlled measurement)
- Bucket: linux-evidence. Iommu cost mechanism resolved: translation overhead scales with page count making huge pages the mitigation not iommu weakening validating the prohibition while explaining the measured costs — iommu evidence hardened.
