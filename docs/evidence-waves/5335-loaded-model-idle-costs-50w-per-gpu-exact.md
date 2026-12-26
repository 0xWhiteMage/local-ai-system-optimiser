# Wave: entry 5335 (2026-12-26)

## 5335. a loaded model held in vram costs 50-52 watts per gpu even fully idle making model residency a continuous power cost independent of inference — user measurement upstream issue — https://github.com/ollama/ollama/issues/1848

- Grade: B (reproducible user measurement)
- Bucket: serving-evidence. The residency power cost replicated: keeping models warm costs tens of watts making unload policy the idle power decision — measured replicated. validates the third power state evidence.
