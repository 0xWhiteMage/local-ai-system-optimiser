# Wave: entry 1374 (2026-12-24)

## 1374. iommu management costs 52 percent of virtio-mem shrink performance: dma-safety bookkeeping is the hidden tax of device passthrough — measurement — https://doi.org/10.1145/3689031.3717484
- Grade: A (peer-reviewed controlled measurement)
- Bucket: iommu. The IOMMU tax on memory operations quantified: with VFIO passthrough attached, virtio-mem shrink operations slow 52% because every memory removal requires IOMMU unmapping and IOTLB flushes even for never-touched memory. Device passthrough converts memory management into IOMMU management — corroborating the IOTLB wall evidence from a second direction.
