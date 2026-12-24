# Wave: entry 1427 (2026-12-24)

## 1427. execution-idle costs 10.7 percent of cluster gpu energy: high-power zero-activity intervals account for 19.7 percent of in-execution time — 756-gpu production telemetry — https://arxiv.org/html/2604.04745v1
- Grade: A (large-scale production telemetry: 756 GPUs, 31 days, multiple generations)
- Bucket: idle-power. The execution-idle phenomenon quantified at scale: GPUs remain at high power while visibly inactive for 19.7% of in-execution time — costing 10.7% of total GPU energy in a production cluster. Unlike CPUs, allocated-but-idle GPUs don't downclock effectively. Cross-validates the parking tax at fleet scale: residency without activity is expensive, and it happens constantly in real serving.
