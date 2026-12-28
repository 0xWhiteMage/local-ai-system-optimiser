# Wave: entry 10227 (2026-12-26)

## 10227. General theory of length-dependent logit rescaling for long-context self-attention: existing analyses suggest inverse-temperature laws ranging from (log n)^0.5 to log n and (log n)^2 — the disagreement is resolved by the gap-counting function of each attention row. Counting how many competitors lie within each gap from the maximum defines an upper-tail accumulation scale that provably gives the critical inverse-temperature scale for softmax concentration: below it top competitors remain unseparated, above it attention entropy collapses. The correct scaling law is row-structure-dependent, not universal — the literature disagreement reflects different implicit gap structures, not error. Long-context attention behavior is a tail-statistics property: temperature choice should follow measured gap-counting in deployment attention patterns rather than a fitted universal law. Attention scaling heuristics calibrated on one data distribution transfer poorly because the gap structure is distribution-dependent. https://arxiv.org/abs/2605.12697

- Grade: B+
- Bucket: correctness-validation
