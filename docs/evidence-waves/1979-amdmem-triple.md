# Wave: entry 1979 (2026-12-25)

## 1979. third independent operator converges on the amdmem parameter set: gttsize plus ttm pages_limit plus page_pool preallocation — with the honest warning about system memory starvation — strix halo testing — https://github.com/lhl/strix-halo-testing/blob/main/llm-bench/README.md
- Grade: B+ (operator documentation with measurements)
- Bucket: amd-platform. Triple convergence on the amdmem mechanism now — three independent operators use the same ttm/gtt parameter family for the same purpose. Also documents amd_iommu=off worth 6% memory reads — measured but prohibited in this project because iommu weakening is a security tradeoff (and the perfopt evidence suggests kernel fixes are the proper path). The project's posture of measuring but refusing the insecure path validated: free performance that costs security isolation is not free.
