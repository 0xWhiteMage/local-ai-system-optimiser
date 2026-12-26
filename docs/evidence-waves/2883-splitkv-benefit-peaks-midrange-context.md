# Wave: entry 2883 (2026-12-26)

## 2883. split-kv decode benefit peaks at mid-range context: 2.98x at 8k shrinking to 1.14x at 128k — parallelism versus overhead tradeoff inverts with sequence length — mpfa measurement — https://arxiv.org/abs/2609.33135

- Grade: B+ (measurement)
- Bucket: decode-physics. The parallelization benefit is context-length-dependent: at short context there is nothing to split, at long context the merge overhead eats the gain — maximum benefit lives in the middle. Even kernel optimization wins are workload-shape-dependent. Decode kernel selection should follow context length, yet most engines ship one configuration.
