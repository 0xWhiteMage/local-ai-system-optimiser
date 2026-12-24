# Wave: entry 1149 (2026-12-24)

## 1149. 3d v-cache barely helps llm inference: each token streams the whole model, evicting 96mb fifty times over — wthrajat measurement — https://www.wthrajat.com/blogs/v-cache-llm-inference/
- Grade: B+ (measured across thread counts and model sizes, mechanism explained)
- Bucket: cache-myths. The 9800X3D's 96 MB L3 barely helps CPU inference: every token reads the entire model (4.9 GB for Q4_K_M 8B), flushing the cache ~50x per token — cache pays only when data is reused before eviction, and LLM weight streaming has zero reuse within a token. The premium X3D feature is worthless for inference; memory path matters, cache size does not.
