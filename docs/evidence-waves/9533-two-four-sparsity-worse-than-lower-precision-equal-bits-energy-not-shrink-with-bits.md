# Wave: entry 9533 (2026-12-26)

## 9533. Sparsity-versus-quantization measurement across three GPU generations and all six transformer GEMM operands: as long as a lower precision is available, adding 2:4 semi-structured sparsity is the worse step — both less accurate and slower at equal bits with metadata counted — because the energy 2:4 discards from each hardware-forced group of four does not shrink with bit-width while quantization error does; only once quantization reaches the lowest supported precision does 2:4 still speed linear layers 1.3-1.7×, with a retrained FP8 2:4 model reaching 27% higher prefill throughput than dense FP8 on H100 at par GSM8K. Compression levers are ordered, not interchangeable. https://arxiv.org/abs/2610.28947

- Grade: A
- Bucket: quantization-compression
