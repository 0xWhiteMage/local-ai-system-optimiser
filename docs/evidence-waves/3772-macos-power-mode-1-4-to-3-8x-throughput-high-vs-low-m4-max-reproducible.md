# Wave: entry 3772 (2026-12-26)

## 3772. macos power mode dramatically affects llm throughput: identical hardware produces 1.4x to 3.8x higher tokens per second in high power versus low power mode — measurement — https://www.kyu.co/posts/local-llm-m4-max-benchmark-2026-05-10/

- Grade: C+ (controlled measurement)
- Bucket: macpower. Strong direct evidence on the experimental macpower tier: power mode is a first-order inference variable on apple silicon with dense models seeing 2-3x swings — the effect is large reproducible and vendor-accessible. Yet correct policy is workload-dependent because low power mode exists for battery and thermal reasons. Evidence supports explicit opt-in not default-on: the benefit is real but so is the reason apple ships the lower default.
