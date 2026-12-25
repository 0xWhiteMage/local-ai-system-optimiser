# Wave: entry 1795 (2026-12-25)

## 1795. sm partitioning does not isolate: global memory bandwidth and l2 remain shared, so a copy kernel co-located in a separate green context degrades llm decode as bandwidth pressure rises — gpu interference mechanism measurement — https://arxiv.org/html/2501.16909
- Grade: A- (peer-reviewed mechanism measurement)
- Bucket: interference. The isolation illusion mechanism: compute partitioning is not resource isolation because memory system sharing persists. Two interference channels distinguished — L2 pollution versus bandwidth contention — with different sensitivities. MPS/MIG-style isolation protects compute but not memory, and decode is memory — so decode gets no protection from SM partitioning at all.
