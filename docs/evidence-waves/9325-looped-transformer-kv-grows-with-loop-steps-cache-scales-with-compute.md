# Wave: entry 9325 (2026-12-26)

## 9325. Looped transformers decouple parameters from memory pressure: reapplying the same layers across loop steps cuts weight memory, but each loop step stores its own keys and values — the KV cache grows linearly with loop count and becomes the main memory bottleneck, so cache scales with compute depth not just context length; loop steps differ substantially in quantization sensitivity. https://arxiv.org/abs/2611.05304

- Grade: A-
- Bucket: memory-hierarchy
