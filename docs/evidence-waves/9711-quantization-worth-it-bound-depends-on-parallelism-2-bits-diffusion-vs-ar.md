# Wave: entry 9711 (2026-12-26)

## 9711. Roofline analysis of diffusion-language-model denoising: the bit-width below which smaller tensors give no further speedup is 2.07 bits for diffusion decoding — 26x higher than for autoregressive decode — because denoising presents many positions per step, raising arithmetic intensity and shifting the memory-bound floor. The useful quantization floor is workload-parallelism-dependent, not model-dependent: parallel generation changes where compression stops paying, so bit-width guidance derived from autoregressive decode does not transfer to diffusion or batched workloads. Additionally the two GLU expert matrices read opposite activation geometry — one shared across experts, one private — so uniform bit allocation wastes bits. https://arxiv.org/abs/2612.40315

- Grade: A
- Bucket: quantization-compression
