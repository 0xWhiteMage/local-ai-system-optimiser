# Wave: entry 1406 (2026-12-24)

## 1406. prefix caching worth 5-6.5x ttft at 8k tokens and statistically identical across vllm and tensorrt-llm — controlled cross-runtime measurement — https://arxiv.org/html/2609.19657
- Grade: A- (controlled paired measurement, reuse on/off ablation)
- Bucket: prefix-caching. Prefix-reuse benefit quantified cleanly: warm-cache TTFT is nearly flat in prefix length while cold TTFT scales linearly — yielding 5-6.5x speedup at 8K prefixes, with hit rates (65% at 1K to 92% at 8K) statistically identical across two independent runtimes. Cache effectiveness is workload-determined not engine-determined: the mechanism is universal.
