# Wave: entry 3396 (2026-12-26)

## 3396. attention sinks solve stream stability at 1.04x perplexity but recall at 8x window stays at 25 percent identical to plain windowing: stability is not memory — measurement — https://arxiv.org/abs/2609.07282

- Grade: A- (peer-reviewed measurement)
- Bucket: kv-cache. The attention-sink limitation measured cleanly: models survive eviction without remembering anything — fluent output masks total recall loss. Explains why perplexity benchmarks overstate eviction quality: the metric tests stability not memory. Agentic workloads depending on old context are silently degraded by sink-based eviction.
