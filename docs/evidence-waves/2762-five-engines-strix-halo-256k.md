# Wave: entry 2762 (2026-12-26)

## 2762. five inference engines measured on strix halo at 256k context: same hardware same model per-engine quantization — engine selection dominates the outcome — controlled comparison — https://www.tgbyte.de/blog/en/five-llm-engines-on-strix-halo/

- Grade: B (controlled measurement comparison)
- Bucket: amd-memory. Engine diversity on identical hardware at long context: five engines with five different quantization formats and speculative strategies produce divergent results — there is no hardware-level answer to serving performance separate from the engine layer. Reinforces the engine-selection-is-first-order finding on the amd platform specifically, and documents that multi-token prediction drafting is now standard across strix halo engines.
