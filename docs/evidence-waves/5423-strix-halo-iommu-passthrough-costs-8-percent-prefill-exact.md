# Wave: entry 5423 (2026-12-26)

## 5423. strix halo igpu prefill slows 7.3-7.9 percent even with iommu passthrough because dma still traverses translation making the iommu cost structural not configurable away — controlled measurement — https://github.com/boxwrench/REM/blob/main/docs/strix-halo-iommu-npu.md

- Grade: B+ (controlled measurement)
- Bucket: amd-evidence. The iommu structural cost on strix halo: even passthrough mode costs prefill because ats pri pasid stay active making the npu igpu trade real — measured. validates iommu weakening prohibition since the cost is small but the security loss large.
