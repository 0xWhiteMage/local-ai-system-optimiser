# Wave: entry 3798 (2026-12-26)

## 3798. kv cache quantization sensitivity is asymmetric: values carry 94 percent of fisher mass but measured output divergence is dominated by keys — per-tensor-type quantization is required — measurement — https://arxiv.org/abs/2610.41825

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The quantization sensitivity inversion documented: fisher information and actual output divergence point at different tensors so allocating precision by either alone is wrong — keys need accuracy for distribution fidelity while values need it for magnitude. Uniform quantization of the cache mistreats both. The answer-extraction gap means measured accuracy losses can vanish under post hoc checks.
