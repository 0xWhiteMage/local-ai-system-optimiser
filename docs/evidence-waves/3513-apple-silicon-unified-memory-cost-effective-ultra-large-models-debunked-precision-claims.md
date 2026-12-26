# Wave: entry 3513 (2026-12-26)

## 3513. compressing models to lower bit precision is not a universal promise of faster inference: apple silicon memory-bandwidth utilization reaches only about 85 percent of theoretical peak and quantization benefits are hardware-dependent — measurement — https://dl.acm.org/doi/10.1145/3771563

- Grade: A- (peer-reviewed measurement)
- Bucket: apple. The apple inference characterization peer-reviewed: unified memory makes apple silicon cost-effective for ultra-large models that overflow gpu vram while quantization speedups fail to generalize across hardware — dequantization overhead and compute throughput reshape the benefit. Replicates the quantization-shape-dependence finding on apple hardware specifically.
