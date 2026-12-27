# Wave: entry 9379 (2026-12-26)

## 9379. CPU-serving memory overcommit measured: llama.cpp commits its entire KV cache before requests use it through start-up zero-filling and cache clearing — unmodified llama.cpp uses 12.3x peak memory versus commit-on-first-write for Qwen2.5-1.5B at 16k context; extra concurrency from honest allocation raises throughput 1.17-1.26x below CPU saturation. https://arxiv.org/abs/2612.02487

- Grade: A
- Bucket: memory-hierarchy
