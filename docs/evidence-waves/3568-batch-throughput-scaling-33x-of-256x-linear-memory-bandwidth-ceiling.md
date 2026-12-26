# Wave: entry 3568 (2026-12-26)

## 3568. throughput grows only 33.8x from batch-1 to batch-256 instead of the ideal 256x: global execution time stays flat until batch-32 then increases proportionally producing 6x slowdown at maximum batch — measurement — https://arxiv.org/html/2503.08311v1

- Grade: B+ (controlled measurement)
- Bucket: inference-physics. The batch-scaling shortfall quantified: sublinearity begins where memory bandwidth saturates — the bandwidth ceiling converts ideal parallel scaling into serial time growth. Batch-32 is the knee on h100-class hardware matching the arithmetic-intensity analysis. Capacity planning with linear scaling assumptions overestimates 7x.
