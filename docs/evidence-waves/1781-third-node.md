# Wave: entry 1781 (2026-12-25)

## 1781. three nodes do not help single-stream latency: the third node adds a hop without adding work per token; cross-node tensor parallel beats pipeline on decode — llmkube two-spark measurement — https://llmkube.com/docs/guides/multi-node-inference
- Grade: B+ (operator controlled measurement)
- Bucket: clustering. Multi-node scaling is stream-count-dependent: single-stream latency gains nothing beyond two nodes because parallelism overhead replaces useful work. Decode halving-cost of KV for agentic workloads quantified. Pipeline versus tensor parallel trade-offs flip depending on phase — deployment topology is workload-shaped even at fixed hardware.
