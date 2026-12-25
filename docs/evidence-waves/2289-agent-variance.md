# Wave: entry 2289 (2026-12-25)

## 2289. agent-traffic service times have high coefficient of variation: exponential-distribution assumptions badly underestimate tail latency — correction term required — capacity planner — https://arxiv.org/pdf/2603.16054v1
- Grade: B+ (validated queueing model)
- Bucket: serving-config. The variance penalty quantified: heavy-tailed service times inflate tail latency beyond classical estimates — capacity planning for agentic workloads must carry larger headroom than for uniform traffic. Matches the memoryless-output evidence: high-variance workloads are structurally harder to serve at high utilization. Utilization targets must be workload-variance-aware.
