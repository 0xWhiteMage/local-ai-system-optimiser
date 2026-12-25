# Wave: entry 2329 (2026-12-25)

## 2329. engine wins are concurrency-dependent even among batching engines: vllm matches llama.cpp at 1 user but doubles throughput at 4 — first-token latency 6x worse — measured — https://souverana.ch/en/insights/ollama-llamacpp-vllm.md
- Grade: B+ (controlled measurement)
- Bucket: serving-config. The single-user versus multi-user split quantified: llama.cpp wins ttft and memory footprint, vllm wins concurrent throughput — crossover at low single-digit concurrency. The correct engine depends on usage pattern not abstract quality. Matches project posture: engine choice stays user-owned with workload-dependent guidance.
