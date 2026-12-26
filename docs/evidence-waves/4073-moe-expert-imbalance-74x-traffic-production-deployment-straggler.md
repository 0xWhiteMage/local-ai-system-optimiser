# Wave: entry 4073 (2026-12-26)

## 4073. moe expert workload imbalance reaches 74x traffic concentration on hot experts in production deployments creating stragglers that dominate per-token latency: moe serving is imbalance-dominated — measurement — https://doi.org/10.1145/3789240.3829201

- Grade: A (production deployment measurement)
- Bucket: serving. The moe production imbalance quantified at scale: expert parallelism theory assumes balanced routing but production gating concentrates load making per-token latency straggler-determined — moe capacity is the hottest expert's capacity. Load imbalance is intrinsic to routing. Moe scaling is straggler-limited.
