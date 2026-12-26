# Wave: entry 3908 (2026-12-26)

## 3908. kv cache quantization tolerance is model-family-dependent: kv4 lossless for mistral while even kv8 degrades llama-family models on long context — measurement — https://proceedings.mlr.press/v235/li24bb.html

- Grade: A (icml measurement)
- Bucket: kv-cache. The kv-quantization family dependence replicated at icml scale: no universal safe kv bitwidth exists — the safe quantization level is a model-architecture property. Replicated across independent studies. Kv compression advice must be per-model-family. Quantization risk is inherited from architecture.
