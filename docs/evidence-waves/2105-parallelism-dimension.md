# Wave: entry 2105 (2026-12-25)

## 2105. context-length parallelization missing on cpu attention: speedups exceed 2x at long context once fixed — threading cannot help when parallelization dimension is absent — engine analysis — https://github.com/ggml-org/llama.cpp/pull/19209
- Grade: A- (engine development measurement)
- Bucket: cpu-inference. Why more threads don't help cpu inference at long context: the parallelization was across query heads only — fewer heads than threads means idle cores regardless of thread count. Explains thread-scaling plateaus in cpu inference: the parallelism dimension is the constraint, not the thread count. Corrects the intuitive add-more-threads response.
