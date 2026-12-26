# Wave: entry 5169 (2026-12-26)

## 5169. quantized kv cache decode costs 20 percent at 8k context but half the speed at 64k because dequantization work grows with context while f16 just streams bytes — measurement — https://sotaaz.com/post/llamacpp-kv-cache-quantization-bench-en

- Grade: B+ (controlled measurement)
- Bucket: quantization-evidence. The kv quantization trap exact: the memory saving that enables long context is repaid in decode time exactly at that context making the tradeoff self-defeating for speed — measured replicated. negative class hardened.
