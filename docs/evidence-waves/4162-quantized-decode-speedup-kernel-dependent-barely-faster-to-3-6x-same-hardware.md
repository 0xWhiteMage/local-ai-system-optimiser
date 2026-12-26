# Wave: entry 4162 (2026-12-26)

## 4162. quantized decode speedup spans barely faster than bf16 to 3.6x faster depending on kernel implementation on identical hardware: quantization benefit is kernel-quality-dependent not bitwidth-determined — measurement — https://arxiv.org/html/2605.30571

- Grade: A- (cross-gpu measurement study)
- Bucket: serving. The quantization kernel dependency quantified: memory savings only convert to speed when kernels are co-designed making quantization advice require kernel-quality matrices — bitwidth does not determine speed. Kernel quality determines speed. Quantization is implementation-dependent.
