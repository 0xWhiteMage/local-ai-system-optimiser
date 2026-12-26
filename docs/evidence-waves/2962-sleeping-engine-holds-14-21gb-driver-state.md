# Wave: entry 2962 (2026-12-26)

## 2962. sleeping vllm engine holds 14-21 gib per gpu beyond weights and kv: decomposition shows cuda graphs, context, nccl and driver allocations — releasable to 3 mib per gpu only with explicit multi-step teardown — upstream measurement — https://github.com/vllm-project/vllm/issues/59055

- Grade: A- (upstream measurement)
- Bucket: serving. The sleeping-memory anatomy quantified: driver-side state not model state dominates sleep footprint — graphs, contexts, communication buffers. Memory reclamation is a teardown-depth question: naive sleep frees less than half, full release needs deliberate per-component handling. Capacity planning with colocated or sleeping engines must model driver state, not just weights.
