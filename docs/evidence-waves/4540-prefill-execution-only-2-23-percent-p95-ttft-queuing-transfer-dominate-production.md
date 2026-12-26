# Wave: entry 4540 (2026-12-26)

## 4540. prefill execution accounts for only 2-23 percent of p95 time-to-first-token with queuing and inter-node kv-cache transfer accounting for the rest making ttft operations-shaped not compute-shaped — production measurement — https://arxiv.org/html/2607.02043

- Grade: A- (production trace measurement)
- Bucket: serving. The ttft composition documented: prefill compute is minor making latency optimization about queueing and transfer not gpu speed — prefill is 2-23 percent. Queue dominates. Compute irrelevant.
