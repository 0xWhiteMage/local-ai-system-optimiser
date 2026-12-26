# Wave: entry 3436 (2026-12-26)

## 3436. production azure traces show median input 218 tokens but p95 over 2000 and coefficient of variation 2.84 input 3.21 output: serving workloads are heavy-tailed beyond static scheduling — measurement — https://dl.acm.org/doi/pdf/10.1145/3832810.3832859

- Grade: A- (peer-reviewed production measurement)
- Bucket: serving. The workload shape quantified from production: variance dwarfs the mean by design — median requests are small but the tail dominates resource consumption. Static batching configuration cannot fit a distribution this wide. Yet another replication that serving configuration is traffic-shaped with no universal point.
