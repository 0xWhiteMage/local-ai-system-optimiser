# Wave: entry 3544 (2026-12-26)

## 3544. production traces show 8b and 70b models deliver nearly the same user-perceived latency despite a 9x parameter gap because ttft is often queueing-driven and a substantial fraction of requests are prefill-queueing dominated — measurement — https://dl.acm.org/doi/epdf/10.1145/3805621.3807650

- Grade: A- (production trace analysis, 337k requests)
- Bucket: serving. The model-size latency paradox documented in production: scheduling and queueing dominate the user experience so much that model scale disappears — capacity management matters more than model selection for latency. Input features weakly predict output length making size-aware scheduling at arrival structurally hard. Validates the queueing-dominated findings at production scale.
