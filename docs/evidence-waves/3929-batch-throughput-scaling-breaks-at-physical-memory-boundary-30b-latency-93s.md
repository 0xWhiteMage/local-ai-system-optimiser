# Wave: entry 3929 (2026-12-26)

## 3929. throughput scaling with batch size breaks sharply at physical memory boundaries: qwen2.5-32b throughput drops after batch 128 with latency spiking to 93 seconds while smaller models scale cleanly — measurement — https://dl.acm.org/doi/full/10.1145/3832810.3832894

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The batch-scaling cliff quantified: throughput grows until aggregate memory demand hits physical capacity then collapses discontinuously — batch size is safe only below a model-specific memory boundary. Serving capacity planning is memory-arithmetic. The batch-latency tradeoff has a discontinuity.
