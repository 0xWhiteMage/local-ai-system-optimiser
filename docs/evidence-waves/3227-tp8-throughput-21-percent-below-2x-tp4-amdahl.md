# Wave: entry 3227 (2026-12-26)

## 3227. vllm throughput at tensor parallelism 8 is 21 percent lower than twice tp4: non-scalable overheads dominate beyond intra-node parallelism — measurement — https://arxiv.org/abs/2606.01927

- Grade: A- (peer-reviewed measurement)
- Bucket: distributed. The tp scaling ceiling measured in production engines: doubling parallelism yields less than zero marginal throughput — communication and synchronization overhead eclipse compute division. Validates the ledger position that tp beyond node-locality is a latency tool not a throughput tool. Adding gpus can subtract performance.
