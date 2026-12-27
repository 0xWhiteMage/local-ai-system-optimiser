# Wave: entry 9474 (2026-12-26)

## 9474. Hybrid-model serving evidence: linear-attention recurrent states are overwritten in place, so prefix caching requires repeatedly saving bulky full state checkpoints — but consecutive states have strong inter-state redundancy because each step decays the prior state before an incremental update, letting anchor-plus-low-rank-residual chains shrink checkpoints 31.3-55.7x with negligible quality loss; hybrid architectures shift the prefix-caching bottleneck from KV bytes to state checkpoint bytes. https://arxiv.org/abs/2611.40264

- Grade: A-
- Bucket: memory-hierarchy
