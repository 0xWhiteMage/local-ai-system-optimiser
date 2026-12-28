# Wave: entry 9901 (2026-12-26)

## 9901. AgentFS production-scale KVM measurement across six AI-agent benchmarks: agent workloads cross four representations — OCI layers, guest filesystem, process state, sandbox snapshot — and existing stacks optimize each stage INDEPENDENTLY, so crossing a boundary loses coupled state or repeatedly materializes and serializes it. Boundary-coupled design improves 100,000-sandbox admission throughput 1.59-1380x, durable snapshots 1.3-73x, and durable rollback 14.8-300x while maintaining crash consistency across 1,200 of 1,200 SIGKILL trials, cutting state-management overhead 20x to under 3 percent of wall time. The composition tax dominates at agent scale: per-stage-optimal systems are far from jointly optimal because the costs concentrate at representation crossings that no single stage owns. State management, not compute, is the binding constraint for sandboxed agent fleets — a workload-class measurement result invisible to single-stage benchmarks. https://arxiv.org/abs/2612.33321

- Grade: A-
- Bucket: memory-hierarchy
