# Wave: entry 9438 (2026-12-26)

## 9438. Data-parallel serving memory bottleneck: each rank managing a private KV cache makes cache access non-uniform — prefix loading is limited to a single PCIe link, cross-rank loading hits slower tiers, and lockstep execution means one rank KV loading delay stalls the whole instance; schedulers must trade cache affinity against compute load balance. Cooperative page ownership pools all PCIe bandwidth and removes the tradeoff. https://arxiv.org/abs/2612.23532

- Grade: A-
- Bucket: memory-hierarchy
