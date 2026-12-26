# Wave: entry 3570 (2026-12-26)

## 3570. engine throughput rankings flip across model families: tensorrt-llm delivers 1.8x vllm on llama-2-7b while lmdeploy leads on qwen2.5-7b: there is no universally fastest engine — measurement — https://arxiv.org/abs/2505.01658

- Grade: B+ (comparative measurement)
- Bucket: serving. The engine-selection model-dependence documented: optimization investments target different computational profiles so the winner depends on what is served — engine benchmarks must name their model. Advice to standardize on one engine sacrifices the model-specific optimum. Validates the engine-choice-is-noise finding for fixed model but inverts it across models.
