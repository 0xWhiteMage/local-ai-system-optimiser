# Wave: entry 3409 (2026-12-26)

## 3409. contrary to earlier assumptions the overhead of chunked prefill is often minimal especially for mqa and gqa models at the long contexts where chunking is most needed — measurement — https://doi.org/10.1145/3759441.3759444

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The chunking-cost model corrected: repeated kv reads were feared quadratic but gqa shrinks the cache proportionally — modern architectures make chunking nearly free exactly where it matters. Architecture advancement changed the scheduling tradeoff. Engine-era-dependent evidence: findings age as models change.
