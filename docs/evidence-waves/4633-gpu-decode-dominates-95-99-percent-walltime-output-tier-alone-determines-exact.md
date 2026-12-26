# Wave: entry 4633 (2026-12-26)

## 4633. gpu generation dominates elapsed inference time at 95-99 percent with generation time set by output tier alone at about 23ms per token flat across input lengths making output length the sole decode time determinant — measurement — https://odr.chalmers.se/server/api/core/bitstreams/e9ac25f2-4a41-450d-8b04-a760ae51286e/content

- Grade: B+ (controlled measurement)
- Bucket: serving. The decode time model confirmed: generation time is output-length-proportional and input-independent making ttft the only input-dependent latency component — output determines decode. 23ms per token. Input irrelevant.
