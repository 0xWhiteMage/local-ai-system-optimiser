# Wave: entry 2805 (2026-12-26)

## 2805. ollama flat memory trend at long prompts reflects a fixed context-length cap not better scaling: fair comparison requires setting ollama_context_length — measurement methodology — https://github.com/nam-ruto/local-llm-memory-profiling

- Grade: C+ (measurement methodology)
- Bucket: measurement-methodology. The silent-cap artifact: memory scaling measurements across engines can compare different actual context lengths because one engine silently caps — flat curves look like better memory scaling but are truncated workloads. Cross-engine memory comparisons must verify the context actually served, not the context requested.
