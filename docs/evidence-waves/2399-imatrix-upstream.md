# Wave: entry 2399 (2026-12-25)

## 2399. imatrix importance-matrix benefit confirmed at 31 percent error reduction for q2 but marginal at q6: benefit scales inversely with bit width — upstream measurement — https://github.com/ggml-org/llama.cpp/pull/4930
- Grade: A- (upstream project measurement)
- Bucket: inference-architecture. The imatrix evidence now replicated in the original upstream pull request: error reduction ratio 0.689 at q2 k, 0.601 at q4 k s, but only 0.833 at q6 k. Calibration data matters exactly where degradation is worst. Combined with the calibration-overfitting evidence: use imatrix at low bits with diverse calibration data.
