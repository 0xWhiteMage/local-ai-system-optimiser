# Wave: entry 1906 (2026-12-25)

## 1906. amd's own published rdna3.5 best-practices flag measured wrong: enabling rocwmma fattn costs up to 145 percent prefill throughput at 8k context on gfx1151 — vendor documentation contradicted on vendor hardware — controlled measurement — https://doi.org/10.5281/zenodo.20404466
- Grade: A- (controlled, full dataset released)
- Bucket: amd-platform. Even vendor documentation fails measurement on the vendor's own hardware: the recommended flag inverts. Separately the vulkan-rocm asymmetry is precision-dependent and traced to a single missing mesa capability — bf16 decode 117-121% faster on rocm while q4 decode is 19-22% faster on vulkan. Backend choice is a quantization-format function, not a performance hierarchy. Evidence-based correction of vendor advice is exactly the project's evidence-first posture validated.
