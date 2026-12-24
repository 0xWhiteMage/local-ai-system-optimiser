# Wave: entry 1159 (2026-12-24)

## 1159. gb10 two-node benchmarking: nvfp4 lowers decode latency to 0.35-0.40x of bf16 — a larger gain than adding a second spark — arxiv 2611.20289 — https://arxiv.org/abs/2611.20289
- Grade: A (peer-reviewed, controlled two-node DGX Spark cluster measurement)
- Bucket: gb10-clustering. Reducing precision BF16 to NVFP4 on one Spark lowers unloaded ITL to 0.35-0.40x — more than doubling hardware at BF16 (0.52-0.60x). Quantization beats scale-out for single-stream latency on GB10; throughput effects are complementary (NVFP4 + TP=2 multiplicative). Weight-only NVFP4 paths can regress prefill through kernel selection — checkpoint internals matter, not just the label.
