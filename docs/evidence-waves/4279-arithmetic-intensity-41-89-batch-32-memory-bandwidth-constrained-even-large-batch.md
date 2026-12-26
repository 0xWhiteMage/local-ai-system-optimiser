# Wave: entry 4279 (2026-12-26)

## 4279. arithmetic intensity at batch-32 is only 41-89 flops per byte for large models: even large-batch serving remains memory-bandwidth-constrained making batch scaling unable to escape memory limits — measurement — https://arxiv.org/html/2507.14397v1

- Grade: A- (controlled measurement)
- Bucket: serving. The batch limitation confirmed: even batch-32 arithmetic intensity is far below machine balance making serving memory-bound at every practical scale — batching cannot escape memory. Intensity is too low. Memory always wins.
