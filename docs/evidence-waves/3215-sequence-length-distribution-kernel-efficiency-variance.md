# Wave: entry 3215 (2026-12-26)

## 3215. attention kernel bandwidth utilization varies from 28 to 73 percent depending on sequence length distribution: uniform and skewed batches need different tile sizes — measurement — https://arxiv.org/pdf/2501.01005v2

- Grade: A- (peer-reviewed measurement)
- Bucket: gpu-compute. The batch-composition performance effect quantified: the same kernel achieves half to three-quarters of bandwidth depending on length distribution — kernel efficiency is workload-distribution-shaped. Explains serving performance variance with traffic mix: identical average lengths with different distributions yield different hardware utilization. Another replication that aggregate metrics hide the operative variables.
