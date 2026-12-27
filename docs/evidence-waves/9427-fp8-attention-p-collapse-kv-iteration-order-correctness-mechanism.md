# Wave: entry 9427 (2026-12-26)

## 9427. FP8 attention correctness mechanism: under attention sinks, forward KV-block iteration order causes P-collapse — a predictable fraction of non-sink softmax probabilities underflow to zero when cast to FP8 — while reverse iteration removes it entirely; kernel iteration order is a numerical-correctness variable in low-precision attention, invisible in throughput benchmarks. https://arxiv.org/abs/2606.06521

- Grade: A
- Bucket: quantization
