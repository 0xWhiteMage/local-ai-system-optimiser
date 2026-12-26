# Wave: entry 4228 (2026-12-26)

## 4228. cold start bottleneck flips with model size: torch.compile dominates at 65 percent for small models while weights loading dominates at 92 percent for large models making optimization target size-dependent — measurement — https://aws.amazon.com/blogs/containers/fast-model-loading-for-ai-inference-on-amazon-eks/

- Grade: A- (vendor production measurement)
- Bucket: serving. The cold start inversion documented: small models are compilation-bound while large models are io-bound making cold start optimization model-size-dependent — the bottleneck flips. Small compiles large loads. No universal fix exists.
