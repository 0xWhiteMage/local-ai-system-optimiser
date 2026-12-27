# Wave: entry 9532 (2026-12-26)

## 9532. MoE offloading correctness measurement on RTX 4090: cache-aware routing combined with asynchronous prefetching makes model outputs depend on transfer timing — the experts used depend on what has physically arrived, so a harness that does not simulate transfer timing no longer evaluates the deployed model; deterministic logical-cache routing decodes 2.2-2.3× faster than exact routing with LRU at 25-50% residency with mean benchmark differences of +0.1 to +0.5 points. Offloaded-inference evaluation is only valid when the execution semantics are timing-independent. https://arxiv.org/abs/2610.34721

- Grade: A
- Bucket: measurement-validity
