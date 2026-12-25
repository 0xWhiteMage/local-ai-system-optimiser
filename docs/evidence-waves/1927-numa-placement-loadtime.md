# Wave: entry 1927 (2026-12-25)

## 1927. numa memory access pattern decides dual-socket inference: rma/lma ratio 1.4 versus 0.0 separates slow from fast token generation — weights placement inherited from loading path determines decode speed — llama.cpp discussion measurement — https://github.com/ggml-org/llama.cpp/discussions/11733
- Grade: B+ (operator measurement with counters)
- Bucket: numa. The mechanism behind multi-socket decode variance: weights placed by the loading path determine remote-memory-access ratios forever after — decode speed is decided at load time. numactl interleaving trades prefill for decode. The one-shot nature of memory placement means no runtime tuning can fix a bad initial placement — another argument for measurement-guided setup over dynamic correction.
