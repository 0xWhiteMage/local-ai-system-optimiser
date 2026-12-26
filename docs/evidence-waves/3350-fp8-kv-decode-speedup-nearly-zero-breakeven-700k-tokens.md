# Wave: entry 3350 (2026-12-26)

## 3350. fp8 kv cache decode latency slope is 96 percent of bf16 slope for sliding-window models: halving memory buys almost no speed with break-even beyond 700k tokens — vendor measurement — https://vllm.ai/blog/2026-04-22-fp8-kvcache

- Grade: A (vendor engineering measurement)
- Bucket: kv-cache. The strongest kv-quantization negative yet from the vendor itself: fp8 kv is a capacity feature with no speed benefit at practical context lengths — decompression cost cancels bandwidth savings. Directly validates the kv-compression-inversion entry with vendor-grade replication. The capacity benefit is real but speed claims are measurement artifacts of very long contexts.
