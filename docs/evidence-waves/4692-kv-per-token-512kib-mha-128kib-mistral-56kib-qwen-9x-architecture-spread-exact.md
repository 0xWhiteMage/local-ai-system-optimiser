# Wave: entry 4692 (2026-12-26)

## 4692. kv cache cost per token spans 9x across architectures from 512 kib for llama mha to 128 kib mistral and 56 kib qwen2.5 making attention architecture the dominant memory capacity variable — measurement — https://arxiv.org/abs/2611.37273

- Grade: B+ (controlled measurement)
- Bucket: gpu. The architecture memory spread exact: same-parameter models differ 9x in per-token memory making capacity planning architecture-first not parameter-first — 512 vs 56 kib. 9x spread. architecture decides.
