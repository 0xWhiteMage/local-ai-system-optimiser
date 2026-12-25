# Wave: entry 2379 (2026-12-25)

## 2379. imatrix calibration data quality determines out-of-domain quality: random diverse calibration beats large clean datasets — overfitting documented — measured — https://github.com/ggml-org/llama.cpp/discussions/5006
- Grade: B+ (controlled measurement)
- Bucket: quantization. The calibration-overfitting effect measured: importance-matrix quantization trained on narrow data loses quality on diverse inputs — the calibration distribution shapes which weights are protected. Quantization quality is data-dependent even before inference begins. Another hidden variable in quant comparisons: which calibration produced the artifact.
