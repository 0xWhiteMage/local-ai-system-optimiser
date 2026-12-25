# Wave: entry 2113 (2026-12-25)

## 2113. bios vram carve-out worth 7-9 percent generation and nothing on prefill on strix halo: measured across configuration change — cross-configuration measurement — https://github.com/humedini/z13-strix-halo-llm
- Grade: A- (controlled cross-configuration measurement)
- Bucket: amd-platform. The carve-out performance effect quantified beyond capacity: memory configuration affects bandwidth allocation, not just size — generation benefits (bandwidth-bound) while prefill doesn't (compute-bound). Validates the amdmem design's attention to bios configuration. Also the active-parameters-not-model-size finding replicated independently: 65gb moe outruns 17gb dense 3x.
