# Wave: entry 3642 (2026-12-26)

## 3642. five months of production traces show ttft driven by queuing rather than prefill compute with 8b and 70b models showing nearly identical user-perceived latency despite 9x parameter gap — measurement — https://dl.acm.org/doi/epdf/10.1145/3805621.3807650

- Grade: A+ (production trace analysis)
- Bucket: serving. The model-size latency irrelevance documented at production scale: latency is operations-shaped not compute-shaped — queueing dominates so model capacity choice does not determine user experience the way benchmarks imply. Observable input features weakly predict output making size-aware scheduling impossible at arrival. 337k requests analyzed.
