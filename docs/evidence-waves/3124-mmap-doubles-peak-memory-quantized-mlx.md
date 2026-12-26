# Wave: entry 3124 (2026-12-26)

## 3124. mmap loading nearly doubles peak memory for quantized models on mlx: lazy evaluation allocates new buffers while mmap-backed originals stay pinned — the opposite of the intended saving — measurement — https://atomgradient.github.io/OptMLX/paper.pdf

- Grade: B+ (controlled measurement)
- Bucket: apple-silicon. The mmap memory trap documented on target-adjacent hardware: zero-copy loading only saves memory when the runtime consumes tensors in place — runtimes that materialize copies during lazy evaluation pay double. Loading strategy interacts with runtime implementation details invisible from outside. Memory-saving features must be validated against the specific engine behavior.
