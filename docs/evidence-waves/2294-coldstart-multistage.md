# Wave: entry 2294 (2026-12-25)

## 2294. cold-start path includes kernel compilation and cuda graph capture beyond weight loading: warmup is multi-stage — production analysis — https://doi.org/10.1145/3801920
- Grade: B+ (industry production analysis)
- Bucket: nvidia. The cold-start decomposition extended: weights are only part — kernel compilation, graph capture, warmup passes all add latency. Optimizing load time alone (directio, prefetch) addresses one component of a multi-stage problem. Cold-start mitigation must be comprehensive or the bottleneck just moves. Consistent with the pipelined-loading evidence.
