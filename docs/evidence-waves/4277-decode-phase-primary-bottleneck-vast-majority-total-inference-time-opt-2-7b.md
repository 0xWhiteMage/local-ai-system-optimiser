# Wave: entry 4277 (2026-12-26)

## 4277. decode phase accounts for the vast majority of total inference time for all tested models: inference time is decode-dominated making decode optimization the primary throughput lever — measurement — https://arxiv.org/html/2503.08311v2

- Grade: A- (controlled measurement)
- Bucket: serving. The decode dominance confirmed: decode consumes most inference time making decode optimization the primary throughput lever — decode is the bottleneck. Prefill is minor. Optimization is decode.
