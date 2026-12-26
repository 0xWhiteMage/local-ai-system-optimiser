# Wave: entry 3224 (2026-12-26)

## 3224. the same llama.cpp build change regresses gemma decode 13 percent while improving qwen 5 percent on identical hardware: regressions are model-family-specific — measurement — https://github.com/ggml-org/llama.cpp/issues/26470

- Grade: B (controlled measurement)
- Bucket: engines. Engine-update risk is not uniform across models: kernel selection changes interact with architecture-specific dimensions — a build can be a regression and an improvement simultaneously depending on the model. Version pinning is per-model, and upgrade validation must cover each deployed model family. Aggregate engine benchmarks hide this completely.
