# Wave: entry 4507 (2026-12-26)

## 4507. vllm time-to-first-token inflates to 2.4x tensorrt-llm at concurrency 32 contradicting single-stream benchmarks making runtime comparison load-dependent — measurement — https://arxiv.org/abs/2609.19657

- Grade: B+ (controlled measurement)
- Bucket: serving. The runtime comparison inversion documented: benchmark results reverse under load making engine evaluation concurrency-dependent — runtime leadership flips. Load determines. Benchmarks mislead.
