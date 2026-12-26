# Wave: entry 4700 (2026-12-26)

## 4700. warm prefill gemms collapse from 92 to 33 percent sm utilization because cublaslt selects smaller tiles for cache-warm shapes making utilization phase-and-cache-state-dependent not workload-intrinsic — measurement — https://arxiv.org/abs/2609.12923

- Grade: A- (controlled measurement, H100 NCU)
- Bucket: gpu. The utilization cache-state dependence: identical prefill work shows 3x different utilization depending on cache warmth because kernel selection changes making utilization snapshots meaningless — 92 vs 33 percent. cache-dependent. context required.
