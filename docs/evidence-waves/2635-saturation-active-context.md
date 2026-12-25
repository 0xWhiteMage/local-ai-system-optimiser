# Wave: entry 2635 (2026-12-25)

## 2635. throughput saturation depends on total active context not just batch size: output length extends inefficient decode phase reducing throughput, input length improves it — measurement — https://arxiv.org/html/2607.29575
- Grade: A- (controlled measurement)
- Bucket: inference-architecture. The saturation structure: batch alone doesn't determine throughput — active kv context does. Long output workloads saturate earlier. Serving capacity planning must model workload shape not just request rate — replication of workload dependent performance evidence in serving configuration.
