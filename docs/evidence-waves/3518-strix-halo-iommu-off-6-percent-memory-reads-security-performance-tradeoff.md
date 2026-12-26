# Wave: entry 3518 (2026-12-26)

## 3518. disabling the amd iommu on strix halo yields about 6 percent faster memory reads though llama.cpp decode gains only about 2 percent: the translation layer costs measurable bandwidth — measurement — https://raw.githubusercontent.com/lhl/strix-halo-testing/main/llm-bench/README.md

- Grade: C+ (independent measurement)
- Bucket: strix-halo. The iommu performance cost measured on target hardware: translation overhead is real but modest for inference workloads — and the security tradeoff makes it correctly out of scope for automation per the project constraints. Logged as evidence of what the iommu costs rather than as a recommendation. The 6-to-2 percent attenuation shows microbenchmark bandwidth overstates application impact.
