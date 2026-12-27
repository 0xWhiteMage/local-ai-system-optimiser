# Wave: entry 9397 (2026-12-26)

## 9397. Kernel-swap correctness audit: holding checkpoint, prompts, hardware, engine, and quantization fixed and swapping only the INT8 linear kernel (CUTLASS vs Triton) inside vLLM, the two arms agree on no end-to-end sequences at all (0/64) — yet the INT32 integer accumulator is exact and order-independent, localizing all divergence to scale application and output rounding after the exact math; kernel selection is a correctness variable even where the core arithmetic is provably exact. https://arxiv.org/abs/2608.13756

- Grade: A
- Bucket: correctness
