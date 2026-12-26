# Wave: entry 3025 (2026-12-26)

## 3025. throughput saturation is governed by total active context — input plus generated tokens across the batch — not batch size alone: longer outputs degrade efficiency progressively — measurement — https://arxiv.org/abs/2607.29575

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The saturation variable corrected: capacity is a function of what is in flight, which grows as generation proceeds — the same server degrades through the lifetime of long generations. Static capacity numbers assume static context; real serving capacity erodes within requests. Capacity planning must model context growth, not just concurrency.
