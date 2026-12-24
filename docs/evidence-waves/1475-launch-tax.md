# Wave: entry 1475 (2026-12-24)

## 1475. kernel launch overhead is 2-6 microseconds per launch: it dominates small-array operations making fusion worth 1.95-2.91x there — systematic gpu study — https://doi.org/10.3390/electronics15051034
- Grade: A- (systematic peer-reviewed measurement)
- Bucket: gpu-mechanics. The launch tax quantified: each CUDA kernel launch costs 2-6us — dominating execution time for small operations, where fusion returns 1.95-2.91x. For large arrays memory transfers dominate and fusion's advantage drops. Decode-time inference is precisely the small-kernel regime: per-token launch overheads are structural costs that batching and graphs exist to amortize.
