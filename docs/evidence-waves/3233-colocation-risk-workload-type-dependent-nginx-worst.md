# Wave: entry 3233 (2026-12-26)

## 3233. cpu colocation risk depends strongly on workload type: nginx costs 78.8 percent throughput and 430 percent ttft while 7zip costs only 5.4 percent on identical hardware — measurement — https://arxiv.org/html/2609.05425v1

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The interference heterogeneity quantified: cache-intensive and syscall-heavy neighbors cost an order of magnitude more than compute-bound ones — core-count isolation is insufficient because the damage is cache and os-service mediated. Explains why some colocated deployments survive and others collapse. Protection policies must screen workload type, not just placement.
