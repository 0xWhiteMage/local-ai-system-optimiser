# Wave: entry 1514 (2026-12-24)

## 1514. kv eviction methods fail progressively with retrieval difficulty: passkey-count scaling breaks token-eviction methods even at moderate compression — lagkv evaluation — https://arxiv.org/html/2504.04704v2
- Grade: A- (systematic evaluation)
- Bucket: kv-cache. Eviction-method robustness is task-load-dependent: methods that hold accuracy on simple retrieval degrade progressively as retrieval difficulty scales (passkey count). Cache-eviction quality can't be characterized at a single difficulty level — production workloads with mixed retrieval demands will find the breaking points that benchmarks miss.
