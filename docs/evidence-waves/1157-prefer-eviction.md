# Wave: entry 1157 (2026-12-24)

## 1157. persistent-frequency eviction reaches 1.9x lru hit rate; non-persistent lfu/arc stay within 7 percent; both lose on agent loops — PREFER — https://doi.org/10.1109/isai-nlp71652.2026.11833437
- Grade: A (peer-reviewed, production traces, live-engine validation on consumer GPU, cross-engine carryover)
- Bucket: kv-eviction. The definitive eviction-policy study: access frequency that persists across evictions is the operative ingredient — non-persistent LFU and ARC stay within 7% of LRU on long-reuse-distance traces. Persistent-frequency eviction gains 25-31% hit rate on multi-tenant workloads, yields up to 10.5% throughput — but loses on recency-heavy agent loops. An advisor simulating a workload sample picks the winner in all four workload families: eviction policy selection is workload-shaped, no universal winner exists.
