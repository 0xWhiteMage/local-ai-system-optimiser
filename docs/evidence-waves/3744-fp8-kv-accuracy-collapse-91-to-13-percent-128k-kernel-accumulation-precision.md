# Wave: entry 3744 (2026-12-26)

## 3744. fp8 kv cache accuracy collapsed from 91 to 13 percent on 128k needle tasks due to tensor-core accumulation precision loss: quantization correctness is kernel-implementation-dependent — measurement — https://vllm.ai/blog/2026-04-22-fp8-kvcache

- Grade: A (vendor measurement)
- Bucket: kv-cache. The quantization implementation trap documented by vllm: hardware documented as fp32 accumulation actually loses precision at large contraction dimensions — fp8 correctness depends on kernel details not the data type. Same fp8 configuration is safe or catastrophic depending on implementation. Vendor stress-testing caught what standard benchmarks missed.
