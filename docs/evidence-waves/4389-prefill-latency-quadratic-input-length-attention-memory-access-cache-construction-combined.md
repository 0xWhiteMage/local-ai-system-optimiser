# Wave: entry 4389 (2026-12-26)

## 4389. prefill latency scales quadratically with input length reflecting combined attention computation memory access and cache construction: long prompt cost is superlinear making input length the dominant serving cost driver — measurement — https://acm-stag.literatumonline.com/doi/10.1145/3841323.3841343

- Grade: B+ (controlled measurement)
- Bucket: serving. The quadratic prefill documented: input length costs quadratically making long prompts disproportionately expensive — prefill is quadratic. Length dominates. Input cost compounds.
