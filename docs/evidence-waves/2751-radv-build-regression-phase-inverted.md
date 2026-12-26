# Wave: entry 2751 (2026-12-26)

## 2751. vulkan radv decode regression 18 percent on radeon 890m between llama.cpp builds while prompt processing improved 17 percent — phase-inverted regression within one engine — upstream report — https://github.com/ggml-org/llama.cpp/issues/32290

- Grade: B+ (upstream reproducible regression report)
- Bucket: amd-driver. The phase-inversion pattern inside engine versions: the same build range that improved prefill 17 percent cost decode 18 — engine upgrades are phase-selective trades, and a version comparison measured on one phase inverts the verdict. Joins the rocm 7.2 prefill-collapse evidence: driver and engine versions are now the largest single-variable performance swings on record, dwarfing every os tunable. Measurement per phase per version is the only defense.
