# Wave: entry 3576 (2026-12-26)

## 3576. the virtual token counter scheduler proves a 2x tight upper bound on service difference between clients while remaining work-conserving: fairness and utilization are compatible in llm serving — measurement — https://nllqi2fkfy-prod.usenix.org/system/files/osdi24-sheng.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The fairness-utilization compatibility proven: token-cost-based accounting enables fair scheduling without wasting capacity — rate limiting is unnecessary when scheduling is fair. Mean latency drops from 759 to 368 versus fcfs while throughput holds. Serving fairness is a scheduling problem not an admission problem.
