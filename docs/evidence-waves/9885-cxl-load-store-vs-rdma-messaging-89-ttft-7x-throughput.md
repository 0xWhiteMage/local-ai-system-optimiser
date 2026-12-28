# Wave: entry 9885 (2026-12-26)

## 9885. Beluga systematic characterization of commercial CXL switch-based memory pooling for LLM KVCache: native load/store access semantics over the CXL fabric deliver near-local memory latency while RDMA-based disaggregated memory pools impose high access latency, complex communication protocols, and synchronization overhead — measured as an 89.6% reduction in TTFT and 7.35x throughput improvement in vLLM over RDMA-based solutions. The interconnect semantic model, not just its bandwidth, determines whether far memory is usable: messaging abstractions force software-managed coherence and copy semantics onto what should be plain memory access, and the protocol cost dominates at cache-line granularity. DRAM capacity per socket is bounded by memory channels, so memory pooling is forced — the choice is only which fabric semantics to pay. Disaggregation systems built on messaging inherit the messaging cost structure; memory semantics must be native. https://arxiv.org/abs/2511.20172

- Grade: A-
- Bucket: memory-hierarchy
