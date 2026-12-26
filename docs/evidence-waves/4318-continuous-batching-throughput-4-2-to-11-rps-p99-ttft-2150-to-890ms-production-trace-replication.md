# Wave: entry 4318 (2026-12-26)

## 4318. continuous batching raises sustained throughput from 4.2 to 11.0 requests per second while lowering p99 ttft from 2150 to 890ms under production azure and burstgpt traces: strict-win replication — measurement — https://spectrumofresearch.com/index.php/sr/article/download/58/58

- Grade: B+ (controlled measurement, production traces)
- Bucket: serving. The continuous batching strict win replicated on production traces: throughput up 2.6x while tail latency halves simultaneously — no tradeoff confirmed. Engine-owned. Strict win replicated.
