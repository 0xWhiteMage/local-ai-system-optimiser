# Wave: entry 4608 (2026-12-26)

## 4608. cold start latency for the same llama 3.1-8b ranges from 4.38 seconds with ollama to 21.68 with sglang 87.28 with vllm and 124.48 with tensorrt-llm making engine choice a 28x startup difference — measurement — https://dl.acm.org/doi/full/10.1145/3731599.3767354

- Grade: A- (peer-reviewed measurement, SC workshop)
- Bucket: serving. The cold-start engine variance quantified: startup time is engine-determined not model-determined with compilation-heavy engines paying 28x making engine selection an autoscaling decision — 4 to 124 seconds. 28x variance. Engine-owned.
