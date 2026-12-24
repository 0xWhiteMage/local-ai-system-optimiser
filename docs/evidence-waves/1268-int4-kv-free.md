# Wave: entry 1268 (2026-12-24)

## 1268. int4 kv cache outruns fp16 on apple silicon with rotation-based quantization; perplexity indistinguishable within seed variance — when quantization is free — https://arxiv.org/abs/2605.05699
- Grade: B+ (controlled multi-seed evaluation, hardware-native int4 path)
- Bucket: kv-quantization. 4-bit KV cache on Apple Silicon: rotation-based quantization is perplexity-indistinguishable from fp16 within seed variance while outrunning fp16 decode — hardware-native int4 paths make KV quantization genuinely free on supporting silicon. The quality/speed trade-off can be zero on both sides when the hardware path exists.
