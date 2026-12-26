# Wave: entry 4288 (2026-12-26)

## 4288. existing llm serving systems use only 20.4-38.2 percent of kv cache memory for actual token states: memory waste is 60-80 percent making memory management the primary capacity constraint — measurement — https://arxiv.org/abs/2309.06180

- Grade: A (peer-reviewed measurement, OSDI)
- Bucket: serving. The memory waste quantified: 60-80 percent of kv memory is wasted making memory management not memory capacity the primary constraint — waste dominates. Capacity is fine. Management is broken.
