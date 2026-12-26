# Wave: entry 5202 (2026-12-26)

## 5202. flash attention at 32k context doubles dense generation on rocm but halves dense prefill on vulkan making the optimal flag backend dependent — measurement — https://thefrontierlab.ai/strix-halo-tuning-tips-measured/

- Grade: B+ (controlled measurement, pinned build)
- Bucket: amd. The flash attention split: the same flag helps rocm and hurts vulkan for dense models making universal attention advice wrong — measured replicated.
