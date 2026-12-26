# Wave: entry 2774 (2026-12-26)

## 2774. apple silicon decode utilizes about 85 percent of theoretical peak memory bandwidth: quantization bit-width reorders bandwidth consumption non-linearly, fp16 deviates thanks to hardware execution support — m2 ultra profiling — https://arxiv.org/html/2508.08531

- Grade: A- (peer-reviewed profiling)
- Bucket: apple-memory. The apple decode ceiling quantified: 85 percent of peak is the realization rate — compare intel arc's 71 percent. Bandwidth consumption does not scale linearly with bit width because dequantization overhead and codebook lookups consume bandwidth too — fp16 can use less effective bandwidth than some quantized formats despite more bits. Quantization speedup is sub-linear in bit reduction, measured at the counter level.
