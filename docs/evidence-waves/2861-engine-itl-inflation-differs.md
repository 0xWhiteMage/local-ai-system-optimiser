# Wave: entry 2861 (2026-12-26)

## 2861. engine itl inflation under load differs categorically: vllm doubles inter-token latency from concurrency 8 to 32 while tensorrt-llm and sglang inflate less — per-step speed not capacity — controlled comparison — https://michalwojdylak.com/blog/llm-inference-benchmarks-vllm-sglang-tensorrt-llm

- Grade: B+ (controlled comparison)
- Bucket: serving. The latency-inflation shape is engine-specific: at equal kv budgets and equal capacity, per-step decode cost inflates at different rates — scheduling and kernel implementation differences appear only under load. Engine comparisons at concurrency 1 miss the differentiating regime entirely: the engines tie unloaded and diverge loaded.
