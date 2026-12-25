# Wave: entry 2364 (2026-12-25)

## 2364. cuda graphs 2.3x speedup on llama-7b batch-1 a100: entirely explained by cpu overhead reduction — gpu kernels starved waiting for dispatch — measurement — https://fireworks.ai/research/cuda-graphs-pytorch-llm-inference
- Grade: A- (controlled measurement)
- Bucket: gpu-inference. The cpu-dispatch bottleneck documented directly: at batch 1 the gpu is faster than the cpu can feed it. The decode bottleneck hierarchy clarified: launch tax binds before bandwidth on fast gpus. Engine quality at batch 1 is substantially a cpu-efficiency question — the gpu is not the constraint. Explains part of why engine implementation quality matters more than hardware for single-user decode.
