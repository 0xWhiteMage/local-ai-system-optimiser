# Wave: entry 3783 (2026-12-26)

## 3783. reactive autoscaling is structurally late for llm serving because replicas take 2-10 minutes to start: delay-aware lookahead alone reduces slo violations 14x — measurement — https://www.computer.org/csdl/proceedings-article/cloudcom/2026/463500a125/2lzk0YMFQsM

- Grade: B+ (controlled measurement on production-derived traces)
- Bucket: serving. The autoscaling timing evidence: no reactive policy can compensate for multi-minute cold starts because load shifts faster than actuation — predictive lookahead is the single largest factor beating sophisticated filtering. Kubernetes scaling of inference is a forecasting problem not a reaction problem. Serving capacity must be provisioned ahead of demand.
