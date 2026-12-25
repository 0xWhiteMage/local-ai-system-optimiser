# Wave: entry 2547 (2026-12-25)

## 2547. fcfs serving with static token budgets causes starvation and unpredictable jitter under heterogeneous workloads: aging scheduling reduces mean latency over 10 percent — measurement — https://arxiv.org/html/2606.09061v1
- Grade: B+ (controlled measurement)
- Bucket: inference-architecture. The serving-fairness problem measured: decode-first scheduling starves long prefill requests and static budgets cannot adapt — serving defaults degrade under workload heterogeneity. Scheduler policy is user-visible performance. Validates that serving configuration matters as much as engine selection under mixed workloads.
