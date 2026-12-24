# Wave: entry 1114 (2026-12-24)

## 1114. quantization format ordering on apple silicon is not portable: mlx affine 4-bit beats nvfp4 and mxfp8 — ure measurements via rigbase — https://getrigbase.com/builds/mac-studio-m5-ultra-256gb-qwen36-35b-a3b-mlx-llamacpp-ure/
- Grade: B (single-system controlled comparison across engines)
- Bucket: quantization-format. Same machine, same model: MLX affine 4-bit 157 tok/s, NVFP4 142, MXFP8 118, llama.cpp GGUF 134-136 — format speed ordering is engine-and-hardware-specific, so cross-platform quantization advice fails; another validation that runtime-owned choices resist universal recommendation.
