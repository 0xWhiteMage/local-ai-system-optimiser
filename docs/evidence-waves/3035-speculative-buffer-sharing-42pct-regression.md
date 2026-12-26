# Wave: entry 3035 (2026-12-26)

## 3035. sharing compute buffers between draft and target contexts caused a 42 percent decode regression on rocm with tensor split plus mtp: memory optimizations interact catastrophically with speculative subsystems — regression documentation — https://github.com/ggml-org/llama.cpp/issues/35137

- Grade: A- (upstream regression documentation)
- Bucket: serving. The buffer-sharing hazard: memory-saving optimizations can cost half of throughput when subsystems share state incompatibly — memory efficiency and execution correctness of fast paths are coupled. Replicates the fragility pattern: speculative decoding multiplies the interaction surface, and memory savings measure well while destroying speed. Memory-efficiency features need performance validation per configuration.
