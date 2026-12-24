# Wave: entry 1344 (2026-12-24)

## 1344. logical-core threading costs 1.5-2x versus physical-core count; the optimum sits slightly off physical-count and is system-dependent — llama.cpp threading evidence — https://github.com/ggerganov/llama.cpp/pull/934
- Grade: B+ (controlled measurements in upstream engineering discussion)
- Bucket: threading. Thread-count scaling measured: running threads equal to logical cores (hyperthreading) costs 1.5-2x versus physical-core count — SMT siblings contend rather than help memory-bound inference. But the true optimum sits slightly below or above physical count depending on system: no universal thread count exists, physical-count is the reasonable default within ~10% of optimal. Corroborates the read-only thread-count advisory posture.
