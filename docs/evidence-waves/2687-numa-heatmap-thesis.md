# Wave: entry 2687 (2026-12-26)

## 2687. memory access pattern heatmaps for llm inference: remote versus local numa node patterns tracked through workload lifetime — training and inference access patterns differ structurally — virginia tech thesis — https://vtechworks.lib.vt.edu/server/api/core/bitstreams/64d13a5f-4f89-4756-86bc-4cb90dad570f/content

- Grade: B (academic measurement)
- Bucket: numa. Inference is read-only against weights with forward-only access order — structurally different from training's update-and-backpropagate pattern, so memory-tiering and placement policies designed for training transfer poorly. The heatmap tooling tracks evolving access patterns through workload lifetime rather than assuming static behavior. Evidence that inference-specific memory policy is its own research object, not a special case of general deep-learning memory management.
