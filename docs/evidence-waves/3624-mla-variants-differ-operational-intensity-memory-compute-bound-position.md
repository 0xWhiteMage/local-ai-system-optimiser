# Wave: entry 3624 (2026-12-26)

## 3624. attention architecture variants exhibit substantially different operational intensities in decode: mla with recompute approaches compute-bound while mha stays memory-bound regardless of kv size — measurement — https://arxiv.org/pdf/2506.02523

- Grade: A- (peer-reviewed measurement)
- Bucket: inference-physics. The attention-method roofline divergence documented: decode memory-boundedness is architecture-dependent not universal — methods trading compute for cache compression can escape the memory wall. Attention design determines whether hardware memory or compute limits serving. Architecture selection is the first-order serving-performance decision.
