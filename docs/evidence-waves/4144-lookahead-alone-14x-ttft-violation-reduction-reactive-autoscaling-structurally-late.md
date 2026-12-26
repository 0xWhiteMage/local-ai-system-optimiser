# Wave: entry 4144 (2026-12-26)

## 4144. delay-aware lookahead alone reduces ttft violations 14x from 63.5 percent reactive to 3.7 percent: reactive autoscaling is structurally late because model loading takes minutes — measurement — https://www.computer.org/csdl/proceedings-article/cloudcom/2026/463500a125/2lzk0YMFQsM

- Grade: A (peer-reviewed kubernetes validation)
- Bucket: serving. The autoscaling lag quantified: replicas take minutes to start because weights must load making purely reactive scaling structurally unable to handle bursts — autoscaling lag is startup-lag-determined. Prediction is mandatory. Reactive scaling is too slow by construction.
