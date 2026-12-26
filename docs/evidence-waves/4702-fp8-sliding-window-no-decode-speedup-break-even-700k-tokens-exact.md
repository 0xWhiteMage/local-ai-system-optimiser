# Wave: entry 4702 (2026-12-26)

## 4702. fp8 kv cache for sliding-window models yields 96 percent of bf16 decode speed meaning almost no speedup despite halving memory with break-even beyond 700k tokens making quantization pointless at practical contexts — vendor measurement — https://vllm.ai/blog/2026-04-22-fp8-kvcache

- Grade: A- (vendor measurement, vLLM)
- Bucket: gpu. The quantization speedup mirage for sliding window: halving memory does not speed decode because the window bounds memory traffic anyway making fp8 a memory-only win with accuracy risk — no speedup. break-even 700k. pointless mostly.
