# Wave: entry 2472 (2026-12-25)

## 2472. model performance degrades over 20 percent accessing middle of long contexts: u shaped primacy recency curve even in explicitly long context models — tacl measurement — https://direct.mit.edu/tacl/article/doi/10.1162/tacl_a_00638/119630/Lost-in-the-Middle-How-Language-Models-Use-Long
- Grade: A (tacl peer-reviewed)
- Bucket: inference-architecture. The canonical lost-in-the-middle evidence: long context capability is positional — models can't reliably use what they can technically hold. Context window size overstates usable context. Capacity planning by context length must discount effective utilization: the memory cost of long context buys less than it appears. In the worst case long context performs worse than no context.
