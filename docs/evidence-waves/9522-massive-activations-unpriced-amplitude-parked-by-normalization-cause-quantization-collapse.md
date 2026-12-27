# Wave: entry 9522 (2026-12-26)

## 9522. Mechanistic quantization analysis across public checkpoints up to 32B: per-token input normalization discards amplitude information, leaving amplitude unpriced by the training loss, so the optimizer parks an unbounded activation outlier at a structural fixed point of causal attention — these outliers appear in every model that leaves the residual write unnormalized and are precisely what causes naive low-bit quantization to collapse; critically, quantization failure is driven by the outlier extreme amplitude, not by the attention its position receives, so attention-sink-centric explanations misattribute the cause and eviction or protection of sink positions treats the wrong mechanism. https://arxiv.org/abs/2612.14305

- Grade: A
- Bucket: quantization-compression
