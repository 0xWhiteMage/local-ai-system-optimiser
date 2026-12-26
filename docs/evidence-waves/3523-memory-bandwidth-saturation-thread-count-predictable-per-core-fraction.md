# Wave: entry 3523 (2026-12-26)

## 3523. memory bandwidth saturation occurs at a predictable thread count equal to total bandwidth divided by single-thread consumption: per-core bandwidth demand is a measurable constant that determines scaling — measurement — https://hparch.gatech.edu/papers/gupta_tr12.pdf

- Grade: B+ (controlled measurement)
- Bucket: measurement. The bandwidth-saturation arithmetic validated: single-thread memory consumption divided into system bandwidth predicts exactly how many threads saturate — scaling beyond that count is pure contention. Explains the cpu-inference core-count cliff mechanistically. Thread scaling benefits terminate at a computable point not gradually.
