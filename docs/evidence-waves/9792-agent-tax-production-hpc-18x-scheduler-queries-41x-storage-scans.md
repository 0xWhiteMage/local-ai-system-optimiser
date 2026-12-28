# Wave: entry 9792 (2026-12-26)

## 9792. Production measurement joining 26 days of eBPF traces across all eight login nodes of an HPC cluster with Slurm accounting: 33% of login-node users ran agents and agent-submitted jobs consumed 41% of GPU-hours, while agents query the scheduler 18 times as often as humans and scan shared storage 41 times as often per active user-day — plus idle sessions pinning DRAM, over-requested resources, and repeated already-fixed mistakes. Operations that were cheap at human pace become load multipliers at agent pace: shared-system capacity planning calibrated to human interaction rates understates the cost of agent users on every shared component. The agent tax is systemic and behavioral, not task-intrinsic — it will appear on any shared system agents join, and per-task cost accounting misses it entirely. https://arxiv.org/abs/2612.22614

- Grade: A+
- Bucket: measurement-validity
