# Wave: entry 5007 (2026-12-26)

## 5007. key matrix quantization error amplifies through attention multiplication and softmax significantly more than value matrix error making k and v asymmetrically sensitive to quantization — measurement — https://arxiv.org/html/2410.13212v1

- Grade: A- (measurement analysis)
- Bucket: serving-evidence. The kv asymmetry: keys are more quantization-sensitive than values because attention multiplies and exponentiates key error making asymmetric quantization necessary — mechanism exact.
