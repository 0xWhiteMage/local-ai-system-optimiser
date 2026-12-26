# Wave: entry 3070 (2026-12-26)

## 3070. inference engine memory overhead differs up to 2gb for identical weights: vllm engine reserve 0.5-2gb versus 0.06-0.25gb for llama.cpp — the difference between fitting and not fitting on small cards — measurement — https://vramcalculator.io/guides/llamacpp-vllm-ollama-vram/

- Grade: C+ (systematic operator measurement)
- Bucket: memory-internals. The engine-capacity tax quantified: serving-oriented engines pre-reserve memory for concurrency whether or not concurrency arrives — single-user deployments pay serving costs for serving benefits they never use. Engine selection is a memory-capacity decision on constrained hardware independent of speed. Ollama adds no memory beyond llama.cpp because it wraps it.
