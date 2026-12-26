# Wave: entry 4134 (2026-12-26)

## 4134. naive per-token cost models underestimate self-hosted inference costs 17.5-36.3x because idle gpu time dominates at low utilization: the cost denominator is utilization not throughput — measurement — https://arxiv.org/abs/2606.11690

- Grade: A- (controlled measurement)
- Bucket: serving. The cost estimation error quantified: assuming gpus run at peak throughput ignores that real serving is arrival-limited making cost per token dominated by idle time not compute — inference cost is utilization economics. Token cost is idle cost. Capacity utilization determines cost.
