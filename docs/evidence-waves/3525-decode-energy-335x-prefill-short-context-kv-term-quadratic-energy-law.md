# Wave: entry 3525 (2026-12-26)

## 3525. fitted decode energy per token is 335 times prefill per token at short context and the kv-context term grows quadratically in completion length with r squared 0.961: energy cost is dominated by decode and context — measurement — https://cs.stanford.edu/~vincewu8/neurips-energy-paper.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: energy. The inference energy law replicated with field-fit coefficients: 0.016 joules per prompt token versus 5.37 per completion token — output tokens dominate energy economics and long generations quadratically so. Energy-aware serving must price completion length not just token count. Validates earlier energy findings with a closed-form law.
