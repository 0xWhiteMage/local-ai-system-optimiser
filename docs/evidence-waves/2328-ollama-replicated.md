# Wave: entry 2328 (2026-12-25)

## 2328. ollama at 32 concurrent delivers 39-74 tok/s aggregate versus vllm 300-936 on identical hardware: engine concurrency gap replicated at scale — measured — https://computingforgeeks.com/ollama-vs-vllm-vs-llama-cpp/
- Grade: A- (controlled multi-gpu measurement)
- Bucket: serving-config. The ollama-no-batching finding replicated comprehensively across three gpus: aggregate throughput barely exceeds single-stream — concurrency gains nothing while vllm scales 5-10x. Time-to-first-token at 32 concurrent is 54-200 seconds for ollama versus 2-8 for vllm. Engine selection is the single largest serving decision, reconfirmed with current versions.
