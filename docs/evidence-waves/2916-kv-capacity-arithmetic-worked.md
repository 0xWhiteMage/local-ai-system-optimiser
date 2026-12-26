# Wave: entry 2916 (2026-12-26)

## 2916. kv capacity arithmetic worked end to end: weights plus reserve subtracted from the utilization fraction leaves the kv pool, divided by per-token bytes gives exact token capacity — 408k tokens for llama 8b on h100 — capacity planning documentation — https://ishwarj.com/writings/llm-inference-6-serving-in-production/

- Grade: B+ (capacity planning documentation)
- Bucket: serving. The capacity model in closed form: token capacity is deterministic arithmetic from four measurable inputs — gpu memory, utilization fraction, weight bytes, reserve. Capacity planning needs no benchmarking: measure the inputs, compute the answer. The per-token kv cost is architecture-determined, so concurrency capacity is a lookup, not an experiment.
