# Wave: entry 2458 (2026-12-25)

## 2458. priority scheduling starves the vast majority of long requests: starvation grows with model size — measured across models — https://arxiv.org/pdf/2409.15104v2.pdf
- Grade: A- (controlled measurement)
- Bucket: serving-config. The priority-inversion cost quantified: naive prioritization doesn't just delay long requests — most never complete. Scheduling policy is a correctness question for long-output workloads, not just latency. Fastserve's starvation-prevention machinery exists because the problem is structural. Serving configuration must account for request-length fairness or lose long requests entirely.
