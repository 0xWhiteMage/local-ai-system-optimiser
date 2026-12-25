# Wave: entry 2520 (2026-12-25)

## 2520. fp8 kv cache yields almost no decode speedup on sliding window models: 96 percent of bf16 slope — break even beyond 700k tokens — vllm measurement — https://vllm.ai/blog/2026-04-22-fp8-kvcache
- Grade: A (upstream engine measurement)
- Bucket: inference-architecture. The fp8 kv performance illusion quantified by the engine itself: halved memory buys no speed for sliding-window architectures — the latency win is architecture-dependent and often absent. Kv quantization is purely a capacity feature for many models. Replication of the kv-compression-inversion evidence from the authoritative source.
