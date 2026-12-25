# Wave: entry 2220 (2026-12-25)

## 2220. kv eviction strategy overhead is architecture-dependent: opt-13b recomputation 10.4s versus swapping 7.2s while llama-3.1-8b differs — forward-pass duration and chunk size both matter — measurement — https://doi.org/10.1109/ipdps64566.2025.00108
- Grade: A- (controlled measurement)
- Bucket: serving-config. The eviction-strategy question has a model-dependent answer: recomputation cost scales with compute, swapping with memory transfer — the better strategy depends on the model's arithmetic intensity. No universal eviction policy: the correct choice is computable from architecture parameters. Yet another measured inversion of a reasonable-sounding universal.
