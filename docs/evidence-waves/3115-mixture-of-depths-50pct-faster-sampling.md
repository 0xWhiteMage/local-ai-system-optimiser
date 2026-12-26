# Wave: entry 3115 (2026-12-26)

## 3115. mixture-of-depths models expend compute non-uniformly across tokens and are up to 50 percent faster in sampling at matched quality: uniform compute allocation is wasteful per-token — measurement — https://arxiv.org/html/2404.02258

- Grade: A- (peer-reviewed measurement)
- Bucket: decode-physics. The compute-uniformity waste documented: transformers spend identical compute on every token regardless of difficulty — dynamic allocation shows the uniform design pays a large unnecessary cost. Future architectures change the bytes-per-token and flops-per-token arithmetic that capacity planning assumes. The decode-cost model is architecture-generation-dependent, not timeless.
