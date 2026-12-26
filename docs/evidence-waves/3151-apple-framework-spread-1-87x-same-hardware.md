# Wave: entry 3151 (2026-12-26)

## 3151. inference framework choice spans 1.17-1.87x throughput on identical apple silicon hardware: vllm-mlx versus llama.cpp across model families — controlled measurement — https://arxiv.org/pdf/2601.19139v2

- Grade: B+ (controlled measurement)
- Bucket: apple-silicon. The engine-selection variable replicated on unified memory: framework overhead dominates small models 1.87x and shrinks toward bandwidth-bound large ones 1.17x — the pattern matches the pcie evidence that engine choice matters most exactly where compute is not saturated. Engine selection remains advisory and workload-dependent.
