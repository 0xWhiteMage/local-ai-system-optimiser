# Wave: entry 1771 (2026-12-25)

## 1771. q6_k is pareto-optimal for production deployment with 0.54 percent quality loss at 1.68x speedup, while q5_k_m is dominated on both dimensions and should generally be avoided — apple silicon systematic measurement — https://atomgradient.github.io/apple-silicon-llm-inference/paper.pdf
- Grade: A- (systematic measurement with perplexity + throughput)
- Bucket: quantization. The quant ladder has dominated rungs: q5_k_m is strictly worse than q6_k on quality AND speed — a non-obvious result since intuition says lower bits mean faster. Token generation speed is monotonic in byte reduction (memory-bound confirmed) but prefill is not. Q2 is practically unusable at 267% perplexity degradation — the quality cliff is between q4 and q3, sharply.
