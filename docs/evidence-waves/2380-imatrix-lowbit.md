# Wave: entry 2380 (2026-12-25)

## 2380. imatrix benefit largest at low bitwidths: q2 error reduced 31 percent, marginal at q6 — original measurement — https://github.com/ggml-org/llama.cpp/pull/4930
- Grade: A- (controlled measurement)
- Bucket: quantization. The imatrix value proposition quantified: significant exactly where quantization hurts most — low bits. The benefit fades as bitwidth rises because there's less error to reduce. Quantization scheme choices are inseparable from calibration method choices at low bitwidths — comparing quants without controlling imatrix use is invalid below q5.
