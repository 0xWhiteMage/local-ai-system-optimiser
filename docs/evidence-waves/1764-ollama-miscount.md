# Wave: entry 1764 (2026-12-25)

## 1764. ollama memory reporting double-counted mmap weights on partial offload — reported sizes 2x reality and false cpu/gpu splits; upstream root cause in how buffer spans are measured — merged fix analysis — https://github.com/ollama/ollama/pull/16709
- Grade: B+ (upstream root-cause with fix)
- Bucket: measurement-methodology. Even the engine's own memory reporting was systematically wrong on partial offload — users making offload decisions from `ollama ps` were steering on corrupted data. Cross-platform (CUDA and Metal both affected). Measurement infrastructure at every layer keeps proving unreliable: trust end-state counters, not derived dashboards.
