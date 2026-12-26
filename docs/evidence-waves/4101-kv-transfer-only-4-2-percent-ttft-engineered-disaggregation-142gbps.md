# Wave: entry 4101 (2026-12-26)

## 4101. engineered kv cache transfer achieves 142 gb/s consuming only 4.2 percent of ttft for 32k prompts: disaggregation transfer cost is negligible when the transport is properly built — measurement — https://kvcache-ai.github.io/Mooncake/performance/vllm/vllm-v1-pd-performance.html

- Grade: B+ (vendor-controlled measurement)
- Bucket: serving. The disaggregation transfer cost quantified: with proper rdma transport kv transfer is a small fraction of end-to-end latency contradicting the assumption that disaggregation is inherently transfer-bound — transfer cost is engineering-dependent. Disaggregation transport is solvable. Kv transfer is not the bottleneck.
