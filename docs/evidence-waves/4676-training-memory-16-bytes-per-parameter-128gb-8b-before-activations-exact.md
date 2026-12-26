# Wave: entry 4676 (2026-12-26)

## 4676. mixed precision training requires 16 bytes per parameter across weights gradients master copy and adam states making an 8b model need 128gb before any activation versus 16gb for inference — documented arithmetic — https://mseyfi.github.io/llm-vlm/transformers/counting-parameters-flops-and-memory-of-a.html

- Grade: B+ (documented arithmetic)
- Bucket: gpu. The training-inference memory ratio exact: training needs 8x the weight memory of inference because optimizer state dominates making inference-capable hardware structurally training-incapable — 16 vs 2 bytes. 8x ratio. inference-only hardware.
