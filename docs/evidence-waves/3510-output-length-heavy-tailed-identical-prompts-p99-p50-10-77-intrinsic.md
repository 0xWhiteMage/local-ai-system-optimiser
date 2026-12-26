# Wave: entry 3510 (2026-12-26)

## 3510. output lengths for identical prompts are heavy-tailed with average p99/p50 ratio 10.77 and coefficient of variation above 1 for 78.6 percent of prompts: scheduling uncertainty is intrinsic to stochastic decoding — measurement — https://proceedings.mlr.press/v306/zheng26ae.html

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The output-length distribution characterized: termination is stochastic per trajectory so even exact knowledge of the prompt cannot bound the response — point-estimate schedulers mismatch the process mathematically. Quantile-based reservation beats mean-based because the tail is heavy. Validates uncertainty-aware scheduling as the correct frame.
