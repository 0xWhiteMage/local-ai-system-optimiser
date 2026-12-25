# Wave: entry 1901 (2026-12-25)

## 1901. ttft increases 18-20x under full eviction restoration: on-demand paging during inference means prefill waits for every faulted page — mzcache measurement — https://arxiv.org/abs/2609.01338
- Grade: A- (controlled measurement)
- Bucket: memory-management. The eviction-restoration cost replicated on-device: swap-out is not free even when compression is worthless — the restoration path is fault-at-a-time through the critical path of prefill. Evicting an inference process is nearly as expensive as cold-starting it, so memory pressure during serving is a latency catastrophe, not a gradual degradation — more evidence that capacity planning is the only protection.
