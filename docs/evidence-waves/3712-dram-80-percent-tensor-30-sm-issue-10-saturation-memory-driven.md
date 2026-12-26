# Wave: entry 3712 (2026-12-26)

## 3712. at throughput saturation dram read bandwidth reaches 80-100 percent while tensor core activity stays below 30 percent and sm issue below 10 percent: saturation is memory-bandwidth-driven with massive compute headroom — measurement — https://arxiv.org/abs/2607.29575

- Grade: B+ (controlled measurement)
- Bucket: inference-physics. The saturation mechanism confirmed with counter-level evidence: increasing active context intensifies memory pressure without increasing compute activity — the compute hardware is mostly idle at the throughput plateau. Adding compute cannot help serving capacity. Validates attention-bandwidth-ceiling findings.
