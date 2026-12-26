# Wave: entry 3084 (2026-12-26)

## 3084. priority scheduling starves 92-100 percent of long requests in llm serving: frequent short-request arrivals continuously occupy resources, worse for larger models — measurement — https://arxiv.org/abs/2409.15104

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The starvation mechanics quantified: shortest-first policies fail at scale because long-request probability of service approaches zero as traffic intensifies — fairness cannot be retrofitted to greedy policies. Serving scheduling is a three-way tradeoff between throughput, tail latency, and starvation resistance. The no-free-lunch pattern again: policy choice is workload-mix-dependent.
