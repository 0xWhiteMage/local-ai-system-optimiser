# Wave: entry 2696 (2026-12-26)

## 2696. vllm production oom from allocator fragmentation: profiling runs in a clean allocator state, fragmentation grows under mixed batches — 384mib allocation fails with 329mib free in fragments — upstream pr — https://github.com/vllm-project/vllm/pull/37428

- Grade: A- (upstream production analysis)
- Bucket: gpu-memory. The profiling-versus-production gap documented upstream: memory looks adequate at startup because the allocator is clean, then fragmentation grows under real mixed-batch load until a large contiguous activation fails while bytes are free. Reserved-minus-allocated fragmentation is invisible to capacity planning based on startup profiling. Operational consequence: KV-cache budgets need fragmentation-aware headroom, and the needed headroom is workload-shape-dependent — no universal fraction exists.
