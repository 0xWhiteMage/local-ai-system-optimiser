# Wave: entry 1958 (2026-12-25)

## 1958. throughput saturation is governed by total active context not batch size alone: input length improves throughput, output length degrades it — decode dominates execution time across all scenarios — saturation modeling measurement — https://arxiv.org/html/2607.29575
- Grade: A- (systematic measurement)
- Bucket: serving-reliability. The batching intuition corrected: what saturates a serving engine is the sum of tokens being processed, so long-output workloads saturate at lower batch sizes than long-input ones. Throughput plateaus are workload-composition-dependent — capacity planning from benchmark batch-sweep curves misleads unless the workload composition matches. Decode dominance confirmed again across all scenarios.
