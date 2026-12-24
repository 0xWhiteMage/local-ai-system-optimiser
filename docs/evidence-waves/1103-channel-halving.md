# Wave: entry 1103 (2026-12-24)

## 1103. dual-channel vs single-channel exactly halves llama.cpp decode: 9.94 vs 4.99 tok/s — openbenchmarking — https://openbenchmarking.org/result/2606304-PTS-COREULTR24
- Grade: B+ (standardized benchmark harness, repeated runs)
- Bucket: memory-configuration. DeepSeek-R1-Distill-8B Q8 CPU decode on the same machine: dual channel 9.94 tok/s, single channel 4.99 tok/s — memory channel population is a literal 2x decode multiplier, the single largest configuration lever for CPU inference after quantization.
