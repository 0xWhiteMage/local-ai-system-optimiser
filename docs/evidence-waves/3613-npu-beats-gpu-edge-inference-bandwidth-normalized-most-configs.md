# Wave: entry 3613 (2026-12-26)

## 3613. edge backend comparison shows npu leading most configurations with gpu winning only for small models: bandwidth-normalized throughput reveals the winner is model-size-dependent not device-absolute — measurement — https://arxiv.org/abs/2511.22334

- Grade: B+ (controlled measurement)
- Bucket: inference-physics. The edge-backend inversion documented: npu dominance flips to gpu at small model sizes because fixed overheads amortize differently — device selection is workload-scale-dependent. Normalizing by peak bandwidth exposes efficiency separate from capability. Backend choice cannot be made independently of model size.
