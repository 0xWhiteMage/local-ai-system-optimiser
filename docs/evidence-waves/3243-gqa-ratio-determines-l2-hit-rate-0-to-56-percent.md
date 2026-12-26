# Wave: entry 3243 (2026-12-26)

## 3243. attention l2 cache hit rate is architecture-determined: mha achieves 0.06 percent while gqa models reach 38-56 percent scaling with q-kv head ratio — measurement — https://doi.org/10.1609/aaai.v40i25.39224

- Grade: A- (peer-reviewed measurement)
- Bucket: kv-cache. The attention-variant memory hierarchy effect quantified: gqa does not just shrink kv bytes — it makes the cache hierarchy functional again. Mha decode bypasses caches entirely while gqa reuses kv across query heads. Model architecture selection determines memory-system behavior at every level: another dimension of the largest memory decision being model selection.
