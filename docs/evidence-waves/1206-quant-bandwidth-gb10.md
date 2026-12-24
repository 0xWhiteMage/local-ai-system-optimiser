# Wave: entry 1206 (2026-12-24)

## 1206. gb10 per-precision decode bandwidth measured: q8 228 gb/s best, nvfp4 dp4a 140, iq2_xxs dequant-compute-bound at 58.6 — ds4-nvfp4-spark analysis — https://github.com/sleepyeldrazi/ds4-nvfp4-spark
- Grade: B (controlled GEMV microbenchmarks on exact GB10 hardware)
- Bucket: quantization-mechanics. Per-format decode bandwidth on GB10: Q8_0 streams at 228 GB/s (bandwidth-bound), NVFP4 dp4a at ~140, Q2_K at 160 — but IQ2_XXS collapses to 58.6 GB/s because its dequantization is COMPUTE-bound, not bandwidth-bound. Lower bit-width does not mean faster decode when dequant cost dominates: decode draws only 33W at 96% utilization, confirming the bandwidth-not-compute binding.
