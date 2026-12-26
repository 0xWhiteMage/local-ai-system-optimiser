# Wave: entry 4652 (2026-12-26)

## 4652. the int4 dequantization penalty is dominated by kernel design rather than hardware limits with optimized gguf improving 4-bit throughput 1.65x over gptq on identical rtx 3090 hardware — measurement — https://ieeexplore.ieee.org/document/11368735

- Grade: A- (peer-reviewed measurement, IEEE)
- Bucket: gpu. The quantization implementation-dependency confirmed at ieee grade: the same bitwidth spans 1.65x depending on kernel maturity making quantization advice kernel-matrix-shaped — kernel-dominated not hardware. gguf beats gptq. matrix required.
