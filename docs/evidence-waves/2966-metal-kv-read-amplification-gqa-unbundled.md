# Wave: entry 2966 (2026-12-26)

## 2966. metal decode flash attention reads the kv cache g times per step without gqa bundling: cuda and sycl already bundle query groups over single kv sweeps — upstream documentation — https://github.com/ggml-org/llama.cpp/pull/30728

- Grade: A- (upstream documentation)
- Bucket: apple-silicon. The kv read amplification quantified: un-bundled gqa multiplies cache reads by the group size — decode reads the same kv bytes 2-8 times redundantly. Explains part of the metal decode gap and confirms the bytes-per-token model: what matters is bytes actually moved, not bytes theoretically needed. Backend implementation details are bandwidth multipliers invisible in benchmarks that do not isolate them.
