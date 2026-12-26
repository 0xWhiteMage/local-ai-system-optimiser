# Wave: entry 4013 (2026-12-26)

## 4013. swap activation collapses edge inference throughput entirely: once working set exceeds memory the serving system enters thrashing producing undefined output rates — memory capacity is a binary gate on edge devices — measurement — https://liberteresearch.org/wp-content/uploads/5-LBRJ3179.pdf

- Grade: B+ (controlled measurement)
- Bucket: serving. The edge capacity cliff documented: inference on memory-constrained devices does not degrade gracefully but falls off a cliff at the capacity boundary — model selection to fit memory is the only viable strategy. Edge serving is capacity-binary. Memory headroom is existential not incremental.
