# Wave: entry 3498 (2026-12-26)

## 3498. decode latency is strongly linear in prefill-decode interference intensity with r squared 0.99: tpot control reduces to regulating the ratio of concurrent prefill tokens per output token — measurement — https://arxiv.org/pdf/2508.01989

- Grade: B+ (controlled measurement)
- Bucket: serving. The interference relationship quantified precisely: decode latency degradation is not stochastic but a deterministic linear function of how much prefill work shares the batch — scheduling can hold tpot by capping interference intensity directly. Explains why neither pure aggregation nor pure disaggregation wins: the optimum is interference-throttled mixing.
