# Wave: entry 3595 (2026-12-26)

## 3595. at batch 256 dram read bandwidth nears saturation while tensor core activity stays below 30 percent and sm issue below 10 percent: throughput saturation is purely memory-driven at scale — measurement — https://arxiv.org/html/2607.29575

- Grade: A- (peer-reviewed measurement)
- Bucket: inference-physics. The utilization decomposition at the plateau: compute units idle while memory saturates — adding compute capability or cores cannot help because the binding constraint is bandwidth. Reinforces the attention-plateau mechanism with counter-level evidence. Hardware balance is irrelevant when one resource saturates alone.
