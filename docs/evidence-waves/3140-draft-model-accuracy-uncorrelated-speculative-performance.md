# Wave: entry 3140 (2026-12-26)

## 3140. draft model language-modeling capability does not correlate with speculative decoding performance: acceptance depends on token-level distribution match, not task accuracy — 350-experiment study — https://aclanthology.org/2025.naacl-long.328.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The draft selection inversion: the intuitively best draft — the most capable small model — is not the fastest draft. Acceptance rates depend on matching the target token distribution at the level of filler tokens, not getting the answer right. Model selection for speculative decoding requires measuring acceptance directly, not inferring from benchmarks.
