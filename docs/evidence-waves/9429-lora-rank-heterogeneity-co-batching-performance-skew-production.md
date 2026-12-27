# Wave: entry 9429 (2026-12-26)

## 9429. Multi-adapter serving measurement on production traces: co-batching heterogeneous LoRA adapters without accounting for rank variability causes severe performance skew — adapters of different sizes have different per-token costs, so rank-agnostic batching underutilizes GPUs and forces over-provisioning; workload-aware rank-aware placement halves GPU count under the same SLO. https://arxiv.org/abs/2511.22880

- Grade: B+
- Bucket: memory-hierarchy
