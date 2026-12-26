# Wave: entry 2928 (2026-12-26)

## 2928. prefill throughput peaks at 512 tokens per chunk on a6000 with marginal 12.5 percent reduction at 256: the chunk size saturating compute is model-and-hardware-determined — sarathi measurement — https://arxiv.org/pdf/2308.16369

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The chunk-size floor quantified: below the compute-saturation size each chunk underutilizes the gpu, above it decode stalls grow — the optimum is where prefill arithmetic intensity crosses the compute ridge. No universal chunk size exists: it depends on model width, hardware ridge point, and slo shape. Chunked prefill configuration is a per-deployment measurement.
