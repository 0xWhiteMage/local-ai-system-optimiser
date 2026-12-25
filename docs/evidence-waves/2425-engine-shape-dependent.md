# Wave: entry 2425 (2026-12-25)

## 2425. llama.cpp versus ollama decode speed diverges under concurrency: llama faster per request, ollama more group throughput at four clients — controlled measurement — https://dvnc.dev/blog/llama-cpp-vs-ollama
- Grade: B+ (controlled measurement, five-wave medians)
- Bucket: serving-config. Even sibling engines sharing the same inference core diverge operationally: per-request speed and group throughput rank differently. Engine selection is a serving-shape question — single-user versus multi-user — not a quality ranking. Replication of the no-universal-engine evidence at fine grain.
