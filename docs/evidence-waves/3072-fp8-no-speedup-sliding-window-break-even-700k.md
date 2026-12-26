# Wave: entry 3072 (2026-12-26)

## 3072. fp8 kv cache gives almost no decode speedup on sliding-window models: itl slope 96 percent of bf16 with break-even beyond 700k tokens — halving memory bought nothing — vendor measurement — https://vllm-project.github.io/2026/04/22/fp8-kvcache.html

- Grade: A (vendor measurement)
- Bucket: kv-cache. The capacity-only benefit replicated by the vendor: fp8 kv quant on sliding-window attention is pure capacity play with zero speed benefit at any practical context — memory savings without latency improvement. Validates the kv-compression-inversion finding with vendor evidence: compression math costs what the bytes saved buy. Kv quantization value is architecture-dependent, not universal.
