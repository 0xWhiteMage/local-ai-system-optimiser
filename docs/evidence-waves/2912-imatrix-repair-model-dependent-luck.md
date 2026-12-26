# Wave: entry 2912 (2026-12-26)

## 2912. imatrix removes 73-92 percent of quantization loss for some models, nothing for others, and can make things worse when plain rounding accidentally helped: quantization error interacts with downstream use randomly — repair measurement — https://arxiv.org/abs/2612.39298

- Grade: A- (peer-reviewed measurement)
- Bucket: quantization. The quantization-luck finding: plain rounding sometimes improves ranking by accident, and the imatrix removes the luck along with the error — measured as a significant-seeming regression that is actually noise correction. Quantization quality is model-artifact-and-downstream-task joint: the same repair helps, does nothing, or hurts depending on which model and which use. No quantization advice is artifact-free.
