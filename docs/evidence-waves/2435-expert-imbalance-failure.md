# Wave: entry 2435 (2026-12-25)

## 2435. extreme expert load imbalance funnels tokens to few experts causing compute and memory bound failures: inference load balancing is a stability requirement — analysis — https://arxiv.org/html/2601.17111v1
- Grade: B+ (analysis)
- Bucket: inference-architecture. The moe stability failure mode: imbalance isn't just inefficiency — overloaded experts cause memory-bound failures. MoE serving has a failure class dense models lack entirely. Capacity planning for moe must model the imbalance tail, corroborating the moe-serving-tax evidence with the failure-mode mechanism.
