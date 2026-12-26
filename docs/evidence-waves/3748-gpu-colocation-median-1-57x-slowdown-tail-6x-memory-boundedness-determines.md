# Wave: entry 3748 (2026-12-26)

## 3748. co-locating llm instances on shared gpus causes median 1.57x latency slowdown reaching 6x at tail: slowdown is governed by memory-boundedness not instance size — measurement — https://arxiv.org/html/2509.06261v3

- Grade: A- (systematic measurement, 13000 samples)
- Bucket: serving. The co-location interference magnitude documented across 13,000 samples: memory-bound interferers hurt memory-bound targets most regardless of compute allocation — sm partitioning does not isolate the memory system. Consolidation savings must be weighed against severe tail violations. Interference is interaction-shaped not resource-shaped.
