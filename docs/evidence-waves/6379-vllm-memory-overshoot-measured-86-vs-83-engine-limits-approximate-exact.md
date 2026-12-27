# Wave: entry 6379 (2026-12-26)

## 6379. production measurement finds vllm using 86.3gb at peak when configured for 83.58gb because activations and buffers live outside the engine budget confirming engine memory limits as approximate and requiring external headroom margins — production measurement — https://www.onprem.ai/en/platform/docs/guides/models-and-deployments/measuring-gpu-memory/

- Grade: B+ (production measurement)
- Bucket: linux-evidence. Memory enforcement evidence quantified: engine limits overshoot by measurable gigabytes so any external memory control must budget above the engine configuration — memory enforcement evidence.
