# Wave: entry 1473 (2026-12-24)

## 1473. lower-bit quantization is not faster across hardware: iq1_m is 1.36x slower than the larger q2_k on apple silicon — platform quantization measurement — https://arxiv.org/abs/2508.08531
- Grade: A- (systematic hardware characterization)
- Bucket: quantization. Compression-speed mythology measured: 1.75bpw IQ1_M runs 1.36x SLOWER than 2.62bpw Q2_K despite being smaller — dequantization cost and non-native precision paths invert the bandwidth benefit. Quantization format choice is a speed decision independent of size: bits-per-weight and tokens-per-second don't monotonically relate.
