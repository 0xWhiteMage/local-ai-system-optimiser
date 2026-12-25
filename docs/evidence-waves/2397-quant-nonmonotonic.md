# Wave: entry 2397 (2026-12-25)

## 2397. quantization quality is non-monotonic in bit width: format implementation details matter as much as the headline bits — scaling granularity and block structure dominate — controlled evaluation — https://arxiv.org/html/2601.14277
- Grade: A- (controlled evaluation)
- Bucket: inference-architecture. The quantization selection evidence: bit-width alone does not predict quality — the same nominal bits yield different degradation depending on format internals. Quantization choice is format-specific, not bit-count-specific. Advice like q4-is-safe oversimplifies: which q4 matters. Advisory-level input for the project's engine guidance.
