# Wave: entry 3346 (2026-12-26)

## 3346. benchmarks keeping data in cache overstate real fft throughput by up to 3.7x: hot measurements answer a different question than production workloads — measurement — https://arxiv.org/abs/2609.32237

- Grade: A- (peer-reviewed measurement)
- Bucket: measurement. The cache-warmth bias quantified on apple silicon: memory-bound kernels measured hot are measuring cache bandwidth not memory bandwidth — the speedup numbers inflate accordingly. Production inference always runs cold at model scale. Explains part of benchmark-to-production transfer failure: measurement temperature is a hidden variable.
