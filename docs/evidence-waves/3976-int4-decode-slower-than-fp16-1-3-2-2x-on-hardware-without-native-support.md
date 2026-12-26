# Wave: entry 3976 (2026-12-26)

## 3976. 4-bit quantization makes batch-1 decode 1.3-2.2x slower than fp16 on gpus without native int4 tensor support despite 2.4x vram savings: dequantization penalty dominates without kernel maturity — measurement — https://ieeexplore.ieee.org/document/11368735

- Grade: A- (peer-reviewed measurement)
- Bucket: kv-cache. The quantization hardware dependency quantified: memory traffic reduction does not translate to speed when dequantization compute exceeds the bandwidth saving — quantization is only attractive with mature low-bit kernels on supporting hardware. Fp16 remains robust on prosumer gpus. Quantization advice needs hardware-kernel matrix validation.
