# Wave: entry 3778 (2026-12-26)

## 3778. attention-based kv importance scores structurally underestimate recent tokens because they have participated in fewer attention computations: eviction based on these scores wrongly removes recent context — measurement — https://arxiv.org/html/2402.06262v2

- Grade: A- (peer-reviewed measurement)
- Bucket: kv-cache. The eviction-scoring bias documented: accumulated attention is a function of cache tenure not importance so scoring methods conflate age with value — the eviction scope construction matters as much as the scoring function. Importance estimation without tenure correction is invalid. Eviction quality depends on controlling for measurement artifacts.
