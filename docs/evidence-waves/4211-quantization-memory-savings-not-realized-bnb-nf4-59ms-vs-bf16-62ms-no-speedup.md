# Wave: entry 4211 (2026-12-26)

## 4211. bnb-nf4 quantized decode at 59.36ms per step barely improves on bf16 62.32ms baseline despite 4x weight traffic reduction: memory savings do not convert to speed without kernel co-design — measurement — https://arxiv.org/html/2605.30571

- Grade: A- (cross-gpu measurement study)
- Bucket: serving. The quantization realization gap quantified: theoretical 4x memory savings produce zero speedup without kernel co-design making quantization advice require kernel implementation verification — memory savings are not speed savings. Kernel determines realization. Bits are not bytes per second.
