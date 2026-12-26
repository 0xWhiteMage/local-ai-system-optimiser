# Wave: entry 2995 (2026-12-26)

## 2995. gpu memory deduplication across colocated llm instances saves 59.8 percent memory enabling 5x instance density with 2.15x throughput: weight sharing is the dominant serverless saving — measurement — https://arxiv.org/html/2610.25219

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The colocation-dedup magnitude: multiple instances of the same model waste memory independently maintaining identical weights — sharing recovers most of it. Instance density limits are duplication artifacts, not real capacity. Relevant to multi-model serving design: deduplication-aware placement multiplies effective capacity without any hardware change.
