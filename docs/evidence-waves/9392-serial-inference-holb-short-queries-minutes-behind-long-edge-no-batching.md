# Wave: entry 9392 (2026-12-26)

## 9392. Local-serving head-of-line blocking measured: serial FCFS backends (Ollama, llama.cpp) delay short factual queries by minutes behind long generation jobs, and continuous batching — the cloud mitigation — requires tens of gigabytes of VRAM for concurrent KV caches, infeasible for memory-constrained local deployments; predictive shortest-job-first admission at a sidecar proxy recovers most of the benefit at 0.029ms per-request cost. https://arxiv.org/abs/2606.07248

- Grade: A
- Bucket: memory-hierarchy
