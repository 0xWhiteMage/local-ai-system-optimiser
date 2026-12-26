# Wave: entry 2685 (2026-12-26)

## 2685. valve production online-offline inference colocation: jointly bounded preemption latency and rate — sub-layer memory reclamation — the interference cost of sharing quantified — production system — https://arxiv.org/abs/2604.07874

- Grade: B+ (production system measurement)
- Bucket: serving-architecture. Colocation of offline work on idle online capacity requires bounded preemption: naive reclamation at iteration boundaries makes preemption slow exactly when bursts arrive during long prefill. The memory-sharing bottleneck is KV-cache unmap/remap on the critical path. Engine-owned but operationally relevant: idle capacity is never free to use — the cost is interference shaped, and the interference is bounded by mechanism design not policy tuning.
