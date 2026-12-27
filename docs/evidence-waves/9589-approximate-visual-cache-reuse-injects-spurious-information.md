# Wave: entry 9589 (2026-12-26)

## 9589. VLM serving analysis: exact prefix caching misses most reuse potential in visual workloads, but directly reusing an approximately-matching cache entry introduces spurious visual information into the current query — tokens belonging to a different image contaminate the representation, and selecting only important tokens for recomputation does not adequately mitigate the contamination because importance scoring is query-independent; safe approximate reuse requires entropy-aware candidate selection plus query-conditioned warmup recomputation. Approximate cache hits are correctness hazards in multimodal serving, not free capacity. https://arxiv.org/abs/2610.25136

- Grade: B+
- Bucket: correctness-validation
