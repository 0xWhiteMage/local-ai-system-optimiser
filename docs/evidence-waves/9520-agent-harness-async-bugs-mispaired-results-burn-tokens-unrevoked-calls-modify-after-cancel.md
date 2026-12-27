# Wave: entry 9520 (2026-12-26)

## 9520. Agent harness correctness analysis: harness bugs silently corrupt agent reasoning and local execution — mis-paired tool results cause repeated work that burns tokens without progress, and unrevoked in-flight tool calls can modify files after user cancellation; achieving async safety is as error-prone as concurrent programming because events mutate shared control state while handlers wait on I/O, and production harnesses have repeatedly fixed such bugs. Agent correctness depends on harness concurrency correctness, not just model quality — a layer most evaluations never test. https://arxiv.org/abs/2612.20556

- Grade: A-
- Bucket: measurement-validity
