# Wave: entry 10055 (2026-12-26)

## 10055. Delta-Softmax attention evaluation on frozen Qwen3.5-9B with only 0.38 percent added parameters: key-selective erasure beats FULL memory in a 2048 MB pool — 54.87 versus 53.28 percent on LongBench v2 — while shrinking the 256K-token state 12x into a 640 MB attention pool. Long-context memory management is not a compression problem with an accuracy cost but a deletion-correctness problem with an accuracy GAIN: persistent facts must remain accessible while overwritten states and closed drafts are physically removed, and append-only memory degrades retrieval through interference. The three memory strategies have distinct failure modes — append-only grows linearly, fixed recurrence hits a rank ceiling, decay weakens persistent facts — and selective erasure is the missing fourth operation. Memory-constrained consumer deployment benefits doubly: smaller state AND better accuracy, because the state contains only what should still be there. Forgetting is a feature to engineer, not a failure to minimize. https://arxiv.org/abs/2612.20844

- Grade: A-
- Bucket: memory-hierarchy
