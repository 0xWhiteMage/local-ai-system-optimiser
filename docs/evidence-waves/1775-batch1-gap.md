# Wave: entry 1775 (2026-12-25)

## 1775. memory-bound but not bandwidth-limited: batch-1 decode achieves only a fraction of bandwidth floors varying 0.19-0.63 across architectures and context lengths — physical ai inference gap — https://arxiv.org/abs/2605.30571
- Grade: A- (systematic cross-architecture measurement)
- Bucket: hardware-limits. Complements the saturation picture: batch-1 decode does NOT reach bandwidth limits either — achieved fractions of the floor vary 3x by architecture and context. The gap between 'memory-bound' and 'bandwidth-limited' is where batching lives: single-stream decode wastes most of the memory system, which is precisely why concurrency multiplies throughput until bandwidth saturates.
