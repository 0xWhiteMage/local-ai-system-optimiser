# Wave: entry 3815 (2026-12-26)

## 3815. vllm upstream now measures allocator fragmentation explicitly because transient workspace peaks hide fragmentation that causes first-step oom: sizing must keep reservation growth free not just allocated peak — upstream — https://github.com/vllm-project/vllm/pull/67296

- Grade: A- (upstream fix documentation)
- Bucket: serving. Allocator fragmentation validated as a first-class production failure mode: models allocating large per-layer workspaces oom on their first large step despite correct-looking warmup peaks — gpu memory capacity is not fungible when fragmented. The uniform-allocation waste on hybrid models reaches 25-80 percent. Engine memory management is itself a capacity variable.
