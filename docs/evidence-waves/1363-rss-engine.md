# Wave: entry 1363 (2026-12-24)

## 1363. engine memory footprints differ 4.75 fold for the same model: vllm-mlx 19.4gb versus turboquant 4.1gb peak rss — backend comparison — https://hiesch.eu/beyond-tokens-per-second.pdf
- Grade: B+ (controlled multi-backend measurement, median-of-3)
- Bucket: engine-variance. Memory footprint is engine-specific, not model-specific: the same 35B-A3B model peaks at 19.4GB RSS under vllm-mlx versus 4.1GB under a TurboQuant backend — a 4.75x spread. Capacity planning by model size alone is wrong; the runtime's cache and allocation behavior dominates residency.
