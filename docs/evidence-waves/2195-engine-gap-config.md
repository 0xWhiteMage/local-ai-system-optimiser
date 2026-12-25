# Wave: entry 2195 (2026-12-25)

## 2195. engine performance gaps largely dissolve when configuration is matched: vendor-default differences in chunked prefill explain most of the vllm-sglang gap — controlled comparison — https://arxiv.org/abs/2611.05991
- Grade: A- (controlled matched-configuration comparison)
- Bucket: serving-config. The engine-comparison confound quantified: practitioners compare vendor defaults, not engines — and defaults differ in exactly the configuration that matters (chunked prefill behaviour). Matching configuration removed most of the measured gap. Engine benchmarks in the wild are largely default-configuration benchmarks. Does not contradict the engine-quality evidence — but the gap sizes in casual comparisons are inflated.
