# Wave: entry 2842 (2026-12-26)

## 2842. llama.cpp upstream fix: threads -1 now uses physical core count instead of hardware_concurrency logical count — hyperthreading oversubscription was the default behavior — upstream commit — https://github.com/ggml-org/llama.cpp/pull/31209

- Grade: A- (upstream fix)
- Bucket: cpu-inference. The upstream admission: the engine's own default was wrong for years because logical-cpu count includes hyperthreads — oversubscription by design. Engine defaults embed hardware assumptions that age badly. Even after the fix, physical count is the right answer only on homogeneous cores — hybrid topology still needs manual thread selection.
