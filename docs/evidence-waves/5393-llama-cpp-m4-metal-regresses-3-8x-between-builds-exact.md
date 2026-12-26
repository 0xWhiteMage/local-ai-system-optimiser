# Wave: entry 5393 (2026-12-26)

## 5393. llama.cpp generation on apple m4 regressed 3.8x between adjacent build versions with identical flags because metal kernel configuration changes silently making engine version a first order mac performance variable — reproducible measurement — https://github.com/ggml-org/llama.cpp/issues/21655

- Grade: B (reproducible measurement)
- Bucket: macgpu-evidence. The engine version sensitivity replicated on mac: 3.8x swings between builds make cross build comparisons meaningless and version pinning advisory — reproduced. driver engine tier hardened.
