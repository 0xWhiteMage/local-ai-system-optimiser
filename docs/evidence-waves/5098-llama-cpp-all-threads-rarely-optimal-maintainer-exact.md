# Wave: entry 5098 (2026-12-26)

## 5098. llama.cpp maintainer confirms using all threads is rarely optimal making default thread counts wrong for inference — maintainer statement — https://github.com/ggml-org/llama.cpp/discussions/572

- Grade: B+ (upstream maintainer)
- Bucket: serving-evidence. The thread count default wrong: engine defaults use all cores despite frequent pessimality making thread configuration a user responsibility — documented.
