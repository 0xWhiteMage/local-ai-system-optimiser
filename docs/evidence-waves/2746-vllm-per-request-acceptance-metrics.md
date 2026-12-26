# Wave: entry 2746 (2026-12-26)

## 2746. vllm per-request acceptance metrics vendor documentation: mean acceptance length, draft acceptance rate, acceptance histogram exposed per response — vendor documentation — https://docs.vllm.ai/en/latest/features/speculative_decoding/acceptance_metrics/

- Grade: A (vendor documentation)
- Bucket: serving-architecture. The measurability gap closing upstream: per-request acceptance distributions now exposed rather than just server aggregates — the infrastructure for knowing whether speculation pays on your traffic exists. Engine-owned but measurement-relevant: acceptance is a distribution with a histogram, not a number, and single-number comparisons hide bimodality.
