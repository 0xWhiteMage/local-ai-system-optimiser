# Wave: entry 2979 (2026-12-26)

## 2979. kv cache quantization tolerance is model-family-dependent: kv8 notably degrades llama-based models but is nearly lossless for vicuna and chatglm families, kv4 lossless for mistral — systematic evaluation — https://arxiv.org/html/2402.18158v2

- Grade: A- (peer-reviewed systematic evaluation)
- Bucket: quantization. The kv-compression-safety mapping: quantization tolerance is an architecture property, not a bit-width property — the same precision is free for one family and costly for another. No universal kv-quantization recommendation exists: each model family needs its own evaluation before compression. Validates requiring per-model evidence over universal guidance.
