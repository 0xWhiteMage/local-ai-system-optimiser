# Wave: entry 3218 (2026-12-26)

## 3218. kv cache quantization tolerance is model-family-dependent: kv4 is lossless for mistral but degrades longchat even at kv8 — same bitwidth opposite outcomes — measurement — https://arxiv.org/html/2402.18158v2

- Grade: A- (controlled measurement)
- Bucket: kv-cache. The kv quantization verdict shaped by model family: architecture determines sensitivity more than bitwidth — no universal safe kv quantization level exists. Explains contradictory operator reports: both lossless and catastrophic measurements are correct for their models. Kv quantization decisions must be per-model validated, never defaulted.
