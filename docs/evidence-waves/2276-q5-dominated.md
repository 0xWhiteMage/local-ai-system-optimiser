# Wave: entry 2276 (2026-12-25)

## 2276. q5_k_m is dominated by q6_k on both quality and speed: pareto-inferior configuration should generally be avoided — apple silicon measurement — https://atomgradient.github.io/apple-silicon-llm-inference/paper.pdf
- Grade: A- (systematic measurement)
- Bucket: quantization. Quantization-choice actionable evidence: the gguf quant lattice has pareto-inferior members — q5_k_m loses to q6_k on both axes. Q8 essentially lossless (0.18% ppl) with highest efficiency score; q4_k_m costs 4% quality; q3 collapses (14.6%); q2 degenerate. Mid-bit preservation confirmed robustly. Users can prune the quant lattice to non-dominated choices.
