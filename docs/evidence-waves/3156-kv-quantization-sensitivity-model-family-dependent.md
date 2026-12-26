# Wave: entry 3156 (2026-12-26)

## 3156. kv cache quantization tolerance is model-family-dependent: kv8 degrades longchat at long context while mistral survives kv4 losslessly — systematic evaluation — https://arxiv.org/html/2402.18158v2

- Grade: A- (peer-reviewed measurement)
- Bucket: kv-cache. The quantization-safety fragmentation documented: no single kv bit-width is safe across model families — architectural differences in attention patterns change quantization sensitivity multiplicatively. Kv quantization advice must be per-model, replicating no-universal-answer inside the compression layer. Long context amplifies the divergence: sensitivity grows with context length.
