# Wave: entry 9639 (2026-12-26)

## 9639. RLVR training measurement across 400 GRPO iterations: asynchronous rollout concentrates context processing into fewer decode steps increasing KV workload per step, and KV quantization accelerates rollout more than weight or activation quantization in matched workloads — but INT4 KV rollout degrades learning even with token-level truncated importance sampling correction, because the sampler mismatch from quantization propagates into what the policy learns, not just how fast it generates; selective INT8 protection of attention sinks and recent context recovers most of the speedup without the learning damage. Quantization tolerance in RL is a training-dynamics question, not an inference-accuracy question. https://arxiv.org/abs/2610.14448

- Grade: A-
- Bucket: quantization-compression
