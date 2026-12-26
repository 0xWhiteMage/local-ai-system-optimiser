# Wave: entry 3890 (2026-12-26)

## 3890. dividing measured decode bytes per token by measured rate recovers exactly the ssd cold sequential ceiling of 2.4 gb/s: the memory-bound decode model is exact not approximate — measurement — https://arxiv.org/abs/2608.18261

- Grade: A- (pre-registered measurement)
- Bucket: measurement. The bytes-divided-by-bandwidth model validated as exact: decode throughput equals bandwidth divided by bytes-per-token with no residual — a 50x bandwidth shortfall means no software optimization can reach usability. Physics bounds decode completely at batch-1. Memory bandwidth is the whole decode story when compute is not the bottleneck.
