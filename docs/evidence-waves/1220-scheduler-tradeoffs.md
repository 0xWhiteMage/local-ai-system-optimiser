# Wave: entry 1220 (2026-12-24)

## 1220. fastserve addresses orca head-of-line blocking but preemption and swapping produce latency costs — accelgen comparative — https://arxiv.org/abs/2503.13737
- Grade: B+ (multi-system comparative evaluation)
- Bucket: scheduling-tradeoffs. Serving-scheduler comparison: ORCA's iteration-level scheduling maximizes throughput but suffers head-of-line blocking; FastServe's preemption fixes the blocking but introduces swap latency costs. Every serving scheduler picks a throughput/latency trade — no configuration dominates, and the choice is workload-SLO dependent.
