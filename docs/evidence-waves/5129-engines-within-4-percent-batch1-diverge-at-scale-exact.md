# Wave: entry 5129 (2026-12-26)

## 5129. vllm sglang and tensorrt-llm perform within 4 percent of each other at batch 1 but diverge at high concurrency making engine choice irrelevant for single-user latency — measurement — https://www.rightnowai.co/blog/vllm-vs-sglang-vs-tensorrt-llm-benchmark

- Grade: B (controlled measurement, same hardware)
- Bucket: serving-evidence. The engine parity at batch1: engine selection does not matter for single-user boxes making the engine decision scale-dependent — measured.
