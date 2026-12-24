# Wave: entry 1451 (2026-12-24)

## 1451. engine advantages are batch-dependent: tensorrt-llm leads vllm 19.8 percent at batch 1 but only 1.7 at batch 64 — controlled comparison — https://doi.org/10.66372/jger.v4i1.12
- Grade: A- (controlled empirical comparison, 3000 prompts per dataset)
- Bucket: engine-variance. Engine rankings dissolve with batch: TensorRT-LLM's advantage over vLLM shrinks from 19.8% at batch 1 to 1.7% at batch 64 — continuous batching equalizes what kernel quality differentiates. Engine selection conclusions depend on operating point: benchmark-at-batch-1 results don't transfer to production serving concurrency.
