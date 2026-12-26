# Wave: entry 3913 (2026-12-26)

## 3913. production analysis of 337k requests shows ttft is often driven by queueing rather than prefill compute especially for small requests: user-perceived latency is operations-shaped — measurement — https://doi.org/10.1145/3805621.3807650

- Grade: A- (production trace measurement)
- Bucket: serving. The ttft decomposition validated on public production traces: scheduling and admission dominate what users experience — prefill optimization targets the wrong component for much real traffic. Capacity and admission control matter more than kernel speed for interactive latency. Serving latency is a queueing outcome.
