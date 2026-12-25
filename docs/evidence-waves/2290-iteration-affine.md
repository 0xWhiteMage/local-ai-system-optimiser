# Wave: entry 2290 (2026-12-25)

## 2290. gpu iteration latency under continuous batching scales linearly with concurrent sequences: w plus h times n — measured parameters for 70b on a100 — measurement — https://arxiv.org/pdf/2603.16054v1
- Grade: B+ (measurement)
- Bucket: serving-config. The batch-scaling law stated cleanly: iteration time is affine in batch size — a fixed cost plus per-sequence marginal cost. Decode slows linearly as batch grows; the throughput-latency tradeoff is arithmetic. Every added concurrent sequence costs every other sequence a fixed latency increment — quantifies the multi-user tension on shared hardware.
