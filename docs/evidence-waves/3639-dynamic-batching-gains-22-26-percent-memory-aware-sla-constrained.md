# Wave: entry 3639 (2026-12-26)

## 3639. memory-aware sla-constrained dynamic batching improves throughput 22-26 percent over static batching on llama-70b by packing to the kv cache capacity limit without violating latency constraints — measurement — https://arxiv.org/pdf/2503.05248

- Grade: B+ (controlled measurement)
- Bucket: serving. The memory-aware batching gain quantified: throughput scales with how closely batching tracks the kv capacity constraint — the constraint is memory not compute. Sla compliance and utilization are compatible when batching is memory-aware. Capacity utilization is a scheduling problem only when memory is the explicit input.
