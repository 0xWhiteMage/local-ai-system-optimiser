# Wave: entry 1780 (2026-12-25)

## 1780. gb10 has no gpudirect rdma: gpu memory cannot be coherently accessed by pcie devices, so nccl stages through host-registered buffers adding extra copies in shared memory — two-node tp2 scaling only 1.36-1.68x measured on gx10 clusters — https://arxiv.org/html/2611.20289
- Grade: A (systematic measurement on target hardware, 148 audited launches)
- Bucket: gb10-architecture. The multi-node scaling ceiling on GB10 is architectural: no GPUDirect means every collective pays host-staging copies through the SAME memory the inference uses. TP=2 across two nodes gains only 36-68% — the interconnect tax eats half the theoretical doubling. Cluster sizing decisions on Spark must price the staging cost, not just the RoCE bandwidth. Exemplary audit discipline: all 148 launches verified NET/IB rather than TCP fallback.
