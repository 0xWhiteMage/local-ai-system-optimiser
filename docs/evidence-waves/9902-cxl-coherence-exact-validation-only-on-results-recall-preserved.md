# Wave: entry 9902 (2026-12-26)

## 9902. Clearline dynamic-ANNS measurement on a real CXL 2.0 device with eight emulated hosts sharing one index at 100M scale: coordinating graph edits through locks or synchronous messages incurs costly round trips, explicit cache-line invalidations slow queries, and skipping them degrades recall — but ANNS tolerates temporary inconsistency in traversal state, requiring exact validation only on RETURNED results plus timely visibility rather than serialized edits. Exploiting the tolerance achieves 8.6-18.6x higher update throughput and 4.1-8.0x higher search throughput. Coherence requirements are workload-semantic, not universal: the correct coherence level is determined by what the consumer validates, not by what the hardware provides — paying for full serialization when only final results need exactness wastes most of the interconnect. Shared-memory designs should derive coherence from consumer validation points rather than defaulting to strongest ordering. https://arxiv.org/abs/2612.20425

- Grade: A-
- Bucket: memory-hierarchy
