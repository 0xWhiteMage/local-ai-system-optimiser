# Wave: entry 5163 (2026-12-26)

## 5163. prefill benchmarks using repeated tokens overestimate real world speed 2x plus because they skip scattered table reads making benchmark composition determinative — measurement — https://github.com/ggml-org/llama.cpp/pull/28136

- Grade: B+ (measurement methodology warning)
- Bucket: measurement. The synthetic benchmark trap: repeated token inputs bypass the io patterns that dominate real prefill making benchmark realism critical — validated.
