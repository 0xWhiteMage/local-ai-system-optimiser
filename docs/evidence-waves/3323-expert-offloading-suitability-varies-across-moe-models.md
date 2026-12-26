# Wave: entry 3323 (2026-12-26)

## 3323. local routing consistency varies widely across moe model families: some models have near-zero segment cache hit potential making expert offloading structurally unsuitable — measurement — https://arxiv.org/html/2505.16056v2

- Grade: A- (peer-reviewed measurement)
- Bucket: moe-serving. The expert-locality variance documented: offloading viability is a model architecture property not a system property — consecutive tokens activate similar experts in some families and scattered experts in others. Cache-based expert offloading cannot be evaluated generically. Another model-dependent system decision: the memory hierarchy strategy must match the weights.
