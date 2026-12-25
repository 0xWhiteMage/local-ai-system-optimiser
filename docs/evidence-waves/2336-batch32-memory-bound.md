# Wave: entry 2336 (2026-12-25)

## 2336. even at batch 32 decode arithmetic intensity stays memory-bandwidth-constrained: 41-89 flops per byte — measured — https://arxiv.org/html/2507.14397v1
- Grade: A- (analysis with measurement)
- Bucket: inference-architecture. The bandwidth-bound regime is inescapable in decode even at serving batch sizes — compute never becomes the binding constraint for dense decode. All decode optimization is memory-system optimization. Reinforces the entire memory-bandwidth-centric evidence line with the arithmetic intensity numbers for frontier models.
