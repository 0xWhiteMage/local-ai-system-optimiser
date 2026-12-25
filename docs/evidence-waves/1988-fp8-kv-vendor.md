# Wave: entry 1988 (2026-12-25)

## 1988. fp8 kv cache on hopper collapses accuracy 91 to 13 percent at 128k context — accumulation precision loss — and sliding-window models gain zero decode speedup despite halved memory — vllm vendor measurement — https://vllm.ai/blog/2026-04-22-fp8-kvcache
- Grade: A (vendor measurement with mechanism analysis)
- Bucket: kv-cache. The kv-quantization evidence sharpened to vendor-grade: fp8 kv has a context-length break-even (~7k tokens on llama-3.1-8b h100) below which it is strictly worse, architecture-dependent benefit (sliding-window models gain nearly nothing in decode slope), and a catastrophic accuracy failure mode at long context from fp32 accumulation precision in tensor cores. Halving memory does not mean doubling capacity benefit when decode slope doesn't improve. The decision is computable per-model per-context-length — another no-universal-configuration replication, now with vendor documentation of the mechanism.
