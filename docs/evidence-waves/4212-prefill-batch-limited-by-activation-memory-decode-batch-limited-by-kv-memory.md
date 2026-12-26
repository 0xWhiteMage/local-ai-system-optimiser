# Wave: entry 4212 (2026-12-26)

## 4212. prefill batch size is limited by activation memory while decode batch size is limited by kv cache memory: the two phases have different memory constraints making memory management phase-specific — measurement — https://arxiv.org/abs/2612.32023

- Grade: A- (controlled measurement)
- Bucket: serving. The phase memory constraint split documented: prefill capacity is activation-bound while decode capacity is cache-bound making unified memory management inherently suboptimal — memory constraints differ by phase. Prefill needs activation. Decode needs cache. Different bottlenecks.
