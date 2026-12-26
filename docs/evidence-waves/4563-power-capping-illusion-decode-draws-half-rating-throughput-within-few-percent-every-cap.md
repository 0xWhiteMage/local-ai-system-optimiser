# Wave: entry 4563 (2026-12-26)

## 4563. power capping does little for decode because kernels wait on hbm and the gpu idles between launches drawing less than half its 700w rating with throughput within a few percent under every cap — measurement — https://arxiv.org/abs/2605.11999

- Grade: A- (controlled measurement, H200, 4 architectures)
- Bucket: serving. The power-cap illusion formalized across attention architectures: decode never approaches the cap so capping is a no-op for the dominant phase while clock locking recovers 32 percent of decode energy — caps no-op in decode. Clock locking works. Architecture classes.
