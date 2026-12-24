# Wave: entry 1207 (2026-12-24)

## 1207. quantization ladder quantified on gb10: 8b bf16 131 to fp8 321 to nvfp4 390 tok/s single-spark — cluster benchmark table — https://arxiv.org/html/2611.20289v1
- Grade: A (controlled, three independent launches per configuration)
- Bucket: quantization. Full precision-ladder measurements: Llama-3.1-8B decode throughput 131 tok/s at BF16, 321 at FP8, 390 at NVFP4 — quantization alone nearly triples throughput without hardware change. Precision is the single largest inference-performance lever on bandwidth-bound hardware, exceeding every OS-level tuning combined.
