# Wave: entry 1872 (2026-12-25)

## 1872. openmp barrier contention at high thread costs up to 44 percent throughput at small batches: cache-line bouncing in libgomp barrier dominates — fixed by removing synchronization points — llama.cpp upstream — https://github.com/ggml-org/llama.cpp/pull/17342
- Grade: A- (upstream engineering with measurements)
- Bucket: scheduling. The thread-scaling ceiling mechanism identified inside the engine: at high thread counts and small batches the synchronization cost exceeds the parallel work. Batch size determines whether more threads help — small-batch high-thread configurations are anti-productive. Corroborates the hybrid-intel barrier evidence: memory-bound parallel work is barrier-dominated, so thread count tuning is batch-size-dependent, not a fixed property.
