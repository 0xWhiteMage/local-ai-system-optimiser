# Wave: entry 9812 (2026-12-26)

## 9812. Measured comparison of deployable quantized configurations on iPhone 15 Pro with Neural Engine participation traced (547 MPSGraph + 547 ANE prediction intervals): Static-W8 scored 59.33 EM / 81.70 F1 and Dynamic-INT4 scored 57.67 EM / 81.42 F1 on a frozen 300-example CMRC2018 subset — both paired confidence intervals include zero, accuracy statistically indistinguishable — yet Dynamic-INT4 decoded faster and used less memory while Static-W8 reached first token sooner and completed the near-4K prefill faster. The authors themselves note the profiles differ in several coupled design choices, so measurements compare deployable configurations rather than isolated precision effects — an honest-negative methodological admission rare in the quantization literature. Precision is not a latency ordering: the same model is faster in decode at one bitwidth and faster in prefill at another. https://arxiv.org/abs/2612.35585

- Grade: A-
- Bucket: quantization-compression
