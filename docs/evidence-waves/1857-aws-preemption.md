# Wave: entry 1857 (2026-12-25)

## 1857. aws vendor guidance on serving memory: preemption by kv swapping or recomputation costs 10-100x latency spikes from thrashing — gpu_memory_utilization start 0.85-0.90 and reduce on preemption events — vendor documentation — https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-inference-architecture-and-best-practices-on-aws/system-optimizations.html
- Grade: A- (vendor documentation)
- Bucket: serving-reliability. Vendor-quantified preemption cost: the 10-100x latency spike figure for kv thrash is now documented by a hyperscaler, not just measured in papers. And the memory-utilization tuning loop is evidence-driven — reduce on observed preemption, not preemptively. max_model_len sizing to workload p95/p99 rather than theoretical max: memory waste is concurrency foregone at 16x ratio in their example.
