# Wave: entry 3946 (2026-12-26)

## 3946. compressing models to lower bit precision is not a defacto promise for faster inference across hardware platforms: dequantization overhead interacts with compute throughput differently on apple versus nvidia — measurement — https://dl.acm.org/doi/10.1145/3771563

- Grade: A (acm sigmetrics measurement)
- Bucket: macgpu. The quantization-platform interaction documented at sigmetrics: quantization benefits depend on whether dequantization or bandwidth dominates — apple silicon unified memory changes the tradeoff versus discrete gpus. Lower precision is not universally faster. Quantization advice is hardware-specific.
