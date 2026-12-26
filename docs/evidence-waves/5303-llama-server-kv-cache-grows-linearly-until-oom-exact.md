# Wave: entry 5303 (2026-12-26)

## 5303. llama server memory grows linearly across multi turn agent sessions because kv cache is never fully reclaimed until the host ooms making long running serving a leak risk — upstream issue — https://github.com/ggml-org/llama.cpp/issues/22781

- Grade: B (reproducible user measurement)
- Bucket: serving-evidence. The kv reclamation leak: agent sessions leak memory in production engines making restart policies and memory headroom operationally necessary — documented.
