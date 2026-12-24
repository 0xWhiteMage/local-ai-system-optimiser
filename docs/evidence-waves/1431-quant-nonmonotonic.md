# Wave: entry 1431 (2026-12-24)

## 1431. quantization quality is non-monotonic in bit width: q5 variants slightly exceed the fp16 baseline and format internals matter as much as the bit label — unified evaluation — https://arxiv.org/html/2601.14277
- Grade: A- (controlled unified evaluation, same base model, official tooling)
- Bucket: quantization. The quantization ladder is not monotone: Q5_0/Q5_1 slightly EXCEED the F16 baseline on downstream benchmarks (regularization-like effect), and within-family variation (Q3_K_S vs Q3_K_L) is as large as cross-bit-width differences — scaling granularity and block structure matter as much as headline bits. 'X-bit quality' is meaningless without the format: bit width is a marketing simplification of a multi-dimensional design space.
