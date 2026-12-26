# Wave: entry 3923 (2026-12-26)

## 3923. kv cache speedup scales from 1.3x to 8.6x with context length but apparent speedup changes substantially under memory pressure: cache benefit is workload-and-system-dependent — measurement — https://doi.org/10.3390/jlpea16040052

- Grade: B+ (controlled measurement)
- Bucket: serving. The kv cache benefit quantified as context-dependent: short prompts barely benefit while long contexts see 8x — cache value is a function of the workload shape being served. Memory pressure silently changes the measured benefit. Benchmark reporting requires residency conditions.
