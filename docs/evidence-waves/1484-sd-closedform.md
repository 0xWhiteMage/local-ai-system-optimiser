# Wave: entry 1484 (2026-12-24)

## 1484. speculative decoding speedup is a closed-form function of acceptance rate and utilization: interpretable model predicts when sd helps or hurts — latency model analysis — https://arxiv.org/html/2605.15051
- Grade: A- (systematic modeling validated against controlled measurements)
- Bucket: speculative-decoding. SD outcomes become predictable: end-to-end latency follows closed-form structure in acceptance rate, draft length, and request rate — meaning whether SD helps is computable before deployment rather than empirical. Utilization determines sign: the same configuration helps at low load and hurts at high. One more knob whose optimum is an operating-point function, not a constant.
