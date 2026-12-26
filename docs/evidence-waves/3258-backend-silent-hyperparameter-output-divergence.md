# Wave: entry 3258 (2026-12-26)

## 3258. the inference backend itself is a silent hyperparameter: five engines produce measurably different benchmark scores for identical models weights and decoding parameters — measurement — https://arxiv.org/html/2605.19537v4

- Grade: A- (peer-reviewed measurement)
- Bucket: measurement. Backend choice alters model outputs not just speed: numerical implementation differences propagate through generation into benchmark-visible divergence. Reproducibility requires pinning the engine — cross-engine benchmark comparisons conflate implementation with capability. Another replication that engine selection is a correctness variable not merely performance.
