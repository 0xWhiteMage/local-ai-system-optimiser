# Wave: entry 5740 (2026-12-26)

## 5740. grace cpu inference optimal thread count is phase dependent — 32 to 36 threads best for decode but all 72 best for prefill making fixed thread count configuration wrong for one of the two phases — reproducible measurement — https://github.com/ggml-org/llama.cpp/discussions/18005

- Grade: B (reproducible user measurement)
- Bucket: engine-evidence. Thread count phase dependency replicated on grace: no single fixed thread count optimal across both phases confirming engine level adaptive configuration as the correct owner — measured.
