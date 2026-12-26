# Wave: entry 3497 (2026-12-26)

## 3497. kv offload prefill transitions to memory-bound at a critical cached-to-prefill ratio determined jointly by model kv footprint and hardware pcie bandwidth: the benefit sign depends on where the workload sits relative to the ratio — measurement — https://arxiv.org/abs/2601.19910

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The kv-offload benefit condition formalized: offloading wins only when transfer cost beats recompute cost which depends on cache reuse density and the pcie bandwidth — dense-model high-reuse workloads cross into offload-favorable territory while sparse or low-reuse workloads never do. Offloading is a per-deployment optimization not a default.
