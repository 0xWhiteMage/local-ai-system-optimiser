# Wave: entry 4015 (2026-12-26)

## 4015. inter-token latency measurement depends on divisor convention and first-chunk semantics: token counting differences inflate throughput measurements making cross-benchmark comparisons invalid — measurement — https://docs.nvidia.com/aiperf/reference/ai-perf-metrics-reference

- Grade: A- (vendor documentation)
- Bucket: measurement. The itl measurement ambiguity documented by vendor: whether the divisor is output length or output length minus one and whether first chunks carry tokens changes reported values — latency arithmetic is convention-dependent. Serving metrics lack standardization. Cross-engine comparisons need formula validation.
