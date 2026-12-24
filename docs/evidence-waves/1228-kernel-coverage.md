# Wave: entry 1228 (2026-12-24)

## 1228. missing kernel implementations collapse performance regardless of bandwidth: 16gb gated-deltanet model 4x slower than 42gb standard model — llama.cpp issue 20354 — https://github.com/ggml-org/llama.cpp/issues/20354
- Grade: B+ (controlled same-hardware comparison isolating the architecture feature)
- Bucket: kernel-coverage. Architecture-feature coverage dominates memory-bandwidth predictions: a 16GB GatedDeltaNet model runs at 12 t/s — 4x slower than a 42GB standard-attention model — because neither Vulkan (no shader) nor ROCm (ineffective cross-compiled kernel) implements the operation at GPU speed. Theoretical bandwidth ceilings mean nothing when a single operation falls back or underperforms; kernel coverage must be verified per architecture per backend.
