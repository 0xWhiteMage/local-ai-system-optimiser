# Wave: entry 2848 (2026-12-26)

## 2848. sarathi-serve measured the hybrid-batching versus chunked-prefills tradeoff directly: generation stalls cap capacity under strict tbt slos regardless of batch size settings — throughput-latency decomposition — https://arxiv.org/html/2403.02310v2

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The scheduling-mechanism decomposition: chunked prefill exists because prefill monopolizes the batch and stalls decode — the stall cost is structural in shared-batch engines. Capacity under latency constraints is set by the worst interaction, not the mean throughput: generation stalls cap what the slo permits regardless of how much batching headroom exists.
