# Wave: entry 5097 (2026-12-26)

## 5097. restricting inference to performance cores on intel hybrid cpus improves throughput 2.4-3x versus all cores because e-core participation hurts memory-bound work — measurement — https://github.com/ggml-org/llama.cpp/discussions/572

- Grade: B (controlled measurement, replicated)
- Bucket: intel-linux. The hybrid penalty exact: e-cores hurt inference making p-core restriction necessary on hybrid intel — measured. thread-count evidence.
