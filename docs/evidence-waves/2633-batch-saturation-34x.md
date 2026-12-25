# Wave: entry 2633 (2026-12-25)

## 2633. serving throughput saturates far below linear scaling: batch 256 delivers only 33.8x the throughput of batch 1 — dram bandwidth saturation is the ceiling — measurement — https://arxiv.org/html/2503.08311v2
- Grade: A- (controlled measurement)
- Bucket: inference-architecture. The batch scaling ceiling quantified: ideal linear scaling would give 256x, reality gives 34x — memory bandwidth saturates and additional batch is waste. The saturation knee is the optimal operating point: beyond it throughput gains are marginal while latency and memory grow. Serving configuration must find the knee per hardware — validates capacity measurement over capacity assumption.
