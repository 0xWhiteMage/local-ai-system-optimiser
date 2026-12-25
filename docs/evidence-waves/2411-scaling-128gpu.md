# Wave: entry 2411 (2026-12-25)

## 2411. strong scaling llm inference across 128 gpus: batch-completion framing quantifies communication overhead against compute gains at datacenter scale — measurement — https://arxiv.org/pdf/2511.09557v2.pdf
- Grade: A- (measurement)
- Bucket: serving-config. Large-scale replication of the scaling-inversion pattern across a100 nvlink nodes: scaling behavior depends on workload composition — prefill-heavy and decode-heavy batches need different topologies. The optimal gpu count is a workload question with no universal answer even at fixed hardware. Reinforces measure-your-workload as the only durable advice.
