# Wave: entry 1707 (2026-12-24)

## 1707. vulkan 29 percent behind rocm on strix halo is an iommu artifact not a backend property: iommu=pt to amd_iommu=off interleaved abab boots, decode unaffected within 1 percent — controlled measurement — https://github.com/baldlawyer/strix-halo-iommu-benchmark
- Grade: A- (exemplary methodology: interleaved multi-boot replication)
- Bucket: measurement-methodology. Backend comparisons can be confounded by kernel DMA configuration: the widely-reported Vulkan-prefill deficit on gfx1151 disappears when the IOMMU is off, with boot-to-boot variance properly quantified at under 2 percent. Model size scales the artifact (up to 31.6% prefill on the largest model). AND the noise floor finding: replicate spread measurement is what makes sub-3% effects detectable at all. NOTE: amd_iommu=off is a prohibited mutation — the value here is diagnostic attribution, not a recommendation.
