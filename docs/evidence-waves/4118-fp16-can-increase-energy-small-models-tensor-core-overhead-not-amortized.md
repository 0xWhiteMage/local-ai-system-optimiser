# Wave: entry 4118 (2026-12-26)

## 4118. lower precision can increase energy consumption for small memory-bound models because tensor core activation overhead is not amortized: quantization energy benefit is model-size-dependent — measurement — https://arxiv.org/pdf/2601.22362

- Grade: A- (controlled measurement)
- Bucket: power. The precision energy inversion documented: fp16 costs more energy than fp32 for small models because specialized compute kernels add overhead without enough work to amortize making precision reduction a size-conditional optimization — lower precision is not always lower energy. Tensor cores cost energy to use. Quantization benefit is scale-dependent.
