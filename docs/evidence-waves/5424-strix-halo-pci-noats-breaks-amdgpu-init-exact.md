# Wave: entry 5424 (2026-12-26)

## 5424. disabling pcie ats on strix halo breaks amdgpu initialization entirely making the apparent workaround a regression — measurement — https://github.com/boxwrench/REM/blob/main/docs/strix-halo-iommu-npu.md

- Grade: B+ (measurement)
- Bucket: amd-evidence. The noats trap: common kernel tuning advice breaks the gpu driver on strix halo making blanket pcie flags dangerous — measured. validates pcie flag prohibitions.
