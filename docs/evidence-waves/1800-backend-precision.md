# Wave: entry 1800 (2026-12-25)

## 1800. rocm versus vulkan asymmetry is precision-dependent not iommu: vulkan +19-22 percent on q4km decode while rocm +117-121 percent on bf16 — single missing bf16 capability in mesa explains it; hip_rocwmma_fattn off yields +145 percent prefill — strix halo backend measurement — https://doi.org/10.5281/zenodo.20404466
- Grade: A- (controlled measurement, dataset published)
- Bucket: engine-compatibility. REFINES the earlier vulkan-rocm finding: the asymmetry direction depends on precision because a driver capability (bf16) is missing in mesa — not an iommu artifact as previously reported. Backend choice interacts with quantization format: there is no universally faster backend, only backend-precision pairs. Flags recommended by vendor best-practices can cost 145% prefill — vendor advice needs measurement too.
