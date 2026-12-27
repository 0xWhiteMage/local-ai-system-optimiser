# Wave: entry 9321 (2026-12-26)

## 9321. Correctly-rounded inference: every stored value is the exact result rounded once, so any two compliant implementations produce identical bits whatever their kernels, batching, parallelism, or GPU — todays FP32 tensor-core results almost always round correctly already, so certified rounding keeps fast arithmetic; specifying the RESULT instead of the implementation removes the one-kernel-order lock-in of batch-invariant approaches. https://arxiv.org/abs/2612.12468

- Grade: A
- Bucket: correctness
