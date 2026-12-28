# Wave: entry 10071 (2026-12-26)

## 10071. MoE expert-parallelism kernel measurement on Qwen3-30B-A3B: persistent fused kernels overlapping communication with computation through warp specialization and one-sided RDMA achieve 35 percent higher forward throughput on 8xH200 but 129 percent on 8xB200, and backward gains of 4 versus 58 percent on the same systems. The identical optimization is worth 3.7x more on the newer interconnect generation — kernel-optimization value is hardware-generation-dependent, because the bottleneck being removed shifts as the balance of compute to fabric bandwidth changes. Results measured on one GPU generation do not transfer even in sign of magnitude ranking to another: optimization guidance derived from H100-era measurements is already stale for B200 deployments. Removing sender-receiver coordination and predefined per-expert token capacity — structural constraints treated as fixed in prior designs — is what unlocks the overlap; the bottleneck was protocol shape, not hardware. Benchmark claims must name their hardware generation as a load-bearing parameter. https://arxiv.org/abs/2612.13720

- Grade: A
- Bucket: memory-hierarchy
