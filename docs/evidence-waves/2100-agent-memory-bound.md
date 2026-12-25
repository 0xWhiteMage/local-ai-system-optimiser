# Wave: entry 2100 (2026-12-25)

## 2100. agentic ai concurrency is memory-bound not cpu-bound: agents average 7-13 percent of one core but peak 2-4gb — memory caps density at 32-64 instances while cpu idles — controlled measurement — https://arxiv.org/html/2602.09345v1
- Grade: A- (controlled measurement)
- Bucket: capacity-planning. The agent-workload resource shape measured: cpu is nearly idle, memory is the constraint — the opposite of traditional compute capacity planning. Inference hosts serving agent workloads must plan memory first. The framework baseline (~185mb) plus tool-call bursts structure means capacity is a peak-memory question with high variance.
