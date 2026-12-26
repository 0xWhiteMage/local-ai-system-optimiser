# Wave: entry 2764 (2026-12-26)

## 2764. multi-numa inference community advice conflicts directly: one operator disables numa balancing, another requires it enabled — no consensus even among experts on identical hardware class — upstream discussion — https://github.com/ggml-org/llama.cpp/discussions/19102

- Grade: B- (upstream practitioner discussion)
- Bucket: numa. Documented expert disagreement on the same question: experienced operators with dual-epyc machines prescribe opposite numa-balancing settings, both with measurements. When experts measuring the same hardware class reach opposite conclusions, the variable controlling the answer is something neither measured — workload phase, model architecture, or kernel version. The strongest possible evidence that numa belongs in advisory-only posture: even the correct answer's direction is not settled.
