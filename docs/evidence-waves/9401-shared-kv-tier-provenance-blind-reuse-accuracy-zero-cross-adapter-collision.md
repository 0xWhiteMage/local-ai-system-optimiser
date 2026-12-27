# Wave: entry 9401 (2026-12-26)

## 9401. Production correctness+security hazard confirmed across engines: shared KV-cache tiers key entries only by token content, erasing provenance — cross-adapter collisions cut accuracy 0.94 to 0.64, incompatible KV representations reduce reasoning accuracy to ZERO, and salt omission enables 93% prompt identification from timing; reproduced across vLLM and two SGLang releases, 12 models, 160+ configurations. The local cache distinguishes adapters, the shared tier does not. https://arxiv.org/abs/2609.38706

- Grade: A
- Bucket: correctness
