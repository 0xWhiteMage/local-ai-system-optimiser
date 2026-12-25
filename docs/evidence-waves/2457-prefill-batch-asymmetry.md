# Wave: entry 2457 (2026-12-25)

## 2457. prefill batching asymmetry: short requests gain throughput from batching, long requests suffer linear latency inflation with no benefit — measured across batch sizes — https://arxiv.org/html/2602.16603
- Grade: A- (controlled measurement)
- Bucket: serving-config. The prefill-batching tradeoff decomposed by request length: batching is a short-request optimization that actively harms long requests. Uniform batch configuration is wrong for heterogeneous workloads — the optimum depends on the request mix. Replication of the no-universal-serving-config evidence with mechanism.
