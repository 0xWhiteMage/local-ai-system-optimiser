# Wave: entry 2600 (2026-12-25)

## 2600. gguf vram usage predictable from gpu layers and context length to within 365mb median error: empirical formula across measurements — analysis — https://oobabooga.github.io/blog/posts/gguf-vram-formula/
- Grade: B+ (empirical analysis)
- Bucket: inference-architecture. Community measurement of gguf memory consumption structure: model memory decomposes predictably — layers times size plus kv factor plus fixed overhead. Partial offload memory is calculable. Operator grade memory planning possible without running the model — but formula error bars of hundreds of mb still matter on constrained systems.
