# Wave: entry 2330 (2026-12-25)

## 2330. ollama num_parallel configuration may not deliver concurrency: throughput unchanged with 4 slots while single-user speed fell — measured — https://souverana.ch/en/insights/ollama-llamacpp-vllm.md
- Grade: B (single-operator measurement)
- Bucket: serving-config. Configuration without verification is worthless: the documented concurrency knob didn't produce concurrent throughput — slots shared or serialized. Consistent with the no-batching finding. Warns against trusting configuration surfaces: measurement is the only evidence the knob works.
