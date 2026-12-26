# Wave: entry 4096 (2026-12-26)

## 4096. production-optimized eagle speculative decoding achieves 1.4-2x speedup even at large batch sizes contradicting naive implementations: speculation value is engineering-quality-dependent — measurement — https://arxiv.org/html/2508.08192

- Grade: A- (production deployment measurement)
- Bucket: serving. The speculation engineering dependency documented: well-implemented speculative decoding survives batch scaling while naive implementations degrade making sd value a function of engineering quality not algorithm — the batch regression is implementation-specific. Speculation works when engineered. Production sd requires production engineering.
