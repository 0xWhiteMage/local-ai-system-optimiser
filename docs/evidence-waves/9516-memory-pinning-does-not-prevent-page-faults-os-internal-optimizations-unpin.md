# Wave: entry 9516 (2026-12-26)

## 9516. RDMA memory semantics analysis: pinning pages does not fully prevent page faults because modern operating systems apply internal optimisations that can relocate or reclaim pinned memory — pinning also imposes long-term costs in programming complexity, pinned-memory limits, and inefficient utilisation. Memory-pinning assumptions baked into high-performance inference and transfer paths are weaker than the API contract suggests, so fault tolerance is needed even in pinned-memory designs. https://arxiv.org/abs/2511.21018

- Grade: B+
- Bucket: memory-hierarchy
