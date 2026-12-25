# Wave: entry 2426 (2026-12-25)

## 2426. ollama parallel contexts multiply memory per slot: kv cache allocation scales linearly with configured parallelism — capacity measurement — https://igprod.net/ollama-vs-llama-cpp
- Grade: B (operator measurement)
- Bucket: serving-config. The concurrency-memory trade quantified: parallelism is not free capacity — each slot allocates its own context. Shared serving capacity is memory-bound in slots, not just model size. Capacity planning must count parallelism multiplied by context memory, corroborating the kv-capacity-planning evidence with concrete numbers.
