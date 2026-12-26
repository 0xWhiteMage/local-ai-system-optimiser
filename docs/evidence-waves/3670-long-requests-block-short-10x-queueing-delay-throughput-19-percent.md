# Wave: entry 3670 (2026-12-26)

## 3670. fifo scheduling causes long requests to inflate short-request p99 queueing delay up to 10.2x and reduce throughput to 0.19x with the degradation worsening as model size increases — measurement — https://arxiv.org/abs/2409.15104

- Grade: B+ (controlled measurement)
- Bucket: serving. The head-of-line blocking magnitude quantified: request-length heterogeneity is a first-order serving variable because execution time variance converts directly into queueing injustice — larger models amplify because their long requests take longer. Fifo is unfair by construction for mixed-length workloads. Scheduling policy is a fairness decision.
