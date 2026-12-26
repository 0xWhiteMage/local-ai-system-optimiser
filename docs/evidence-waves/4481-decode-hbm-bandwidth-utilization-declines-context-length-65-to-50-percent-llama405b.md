# Wave: entry 4481 (2026-12-26)

## 4481. decode hbm bandwidth utilization declines from 65 to 50 percent as context length grows while gpu utilization stays near 98 percent making long-context decode increasingly inefficient — measurement — https://arxiv.org/abs/2605.19775

- Grade: B+ (controlled measurement, large models)
- Bucket: serving. The context-length bandwidth decline documented: longer contexts reduce memory system efficiency making million-token inference fundamentally wasteful — bandwidth drops with context. 65 to 50 percent. Length costs efficiency.
