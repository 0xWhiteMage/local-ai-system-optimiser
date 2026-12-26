# Wave: entry 3392 (2026-12-26)

## 3392. the effect of quantization on serving efficiency is decided by the system bottleneck rather than gpu generation: memory-bound compute-bound and communication-bound cases each want different formats — measurement — https://doi.org/10.1016/j.neucom.2026.135716

- Grade: A (peer-reviewed measurement)
- Bucket: quantization. The quantization no-universal-answer confirmed across three gpu generations: w4a16 wins synchronous single-stream while w8a8 wins asynchronous continuous batching — the bottleneck not the hardware decides. Deployments must match format to operating point; there is no best quantization. Explains contradictory operator findings.
