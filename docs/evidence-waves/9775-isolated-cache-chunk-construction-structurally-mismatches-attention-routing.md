# Wave: entry 9775 (2026-12-26)

## 9775. Serving measurement across RULER, LongBench, and HELMET on multiple models: encoding reusable context chunks in isolation — the default in cache composition — treats unknown future context as empty and introduces substantial attention-routing mismatch between offline cache construction and online use; conditioning construction on a fixed request-independent surrogate context that is discarded before inference improves accuracy 2.1-12.7% over existing methods, most under limited recomputation budgets and longer contexts. Prefix caching is exact only because the prefix never moves: chunk-level cache reuse is inherently approximate because attention is contextual, and the error is structural in the construction protocol, not fixable by selection or repair at inference time alone. Cache composability claims must state the construction-context assumption. https://arxiv.org/abs/2612.32638

- Grade: A-
- Bucket: memory-hierarchy
