# Wave: entry 1814 (2026-12-25)

## 1814. online kv-cache tiering policies structurally separate tail from median: every online policy's ttft p99 sits far above p50 because demotion victims pay the full nvme penalty at prefill — residency established before admission closes the gap — tenure measurement — https://doi.org/10.1145/3828161.3857864
- Grade: A (peer-reviewed systems measurement, 17 policies compared)
- Bucket: memory-management. The tiering tail mechanism identified: online eviction creates a victim class whose prefill pays full storage latency, so tail degradation is structural rather than incidental. Queue-time prefetch is what actually hides nvme — the transfer must happen while the request waits, not when it runs. lru evicts 81-83% of prefetched blocks before use when dram fills: prefetch without admission control is wasted bandwidth.
