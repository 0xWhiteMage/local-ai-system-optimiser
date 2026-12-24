# Wave: entry 1299 (2026-12-24)

## 1299. sparse prefill attention patterns: 27.78x speedup at 256k context and 1.71x even at 4k — flashprefill — https://arxiv.org/html/2603.06199
- Grade: A- (controlled end-to-end TTFT integration measurement in vllm)
- Bucket: prefill-scaling. Attention sparsity exploited without search overhead: dynamic vertical/slash/block patterns with thresholding deliver 27.78x prefill speedup at 256K context and — unusually — 1.71x even at 4K where most sparse methods degrade. End-to-end TTFT improves up to 5.02x at 128K in production vLLM. Sparse attention has crossed into net-positive at all context lengths.
