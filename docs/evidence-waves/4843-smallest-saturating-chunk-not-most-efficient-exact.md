# Wave: entry 4843 (2026-12-26)

## 4843. choosing the smallest chunk size that saturates prefill throughput is not the most efficient strategy because decode piggybacking value depends on the p:d ratio making saturation-based sizing wrong — measurement — https://arxiv.org/html/2308.16369

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The sizing heuristic inversion: intuitive chunk sizing by saturation ignores the decode-overlap economics making naive tuning counterproductive — counterintuitive. ratio-dependent. careful design needed.
