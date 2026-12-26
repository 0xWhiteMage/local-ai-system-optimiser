# Wave: entry 3394 (2026-12-26)

## 3394. colocated serving achieves best ttft across all batch sizes despite interference while disaggregation benefits are most pronounced for prefill-heavy traffic: splitting phases is workload-conditional — measurement — https://dl.acm.org/doi/10.1145/3805621.3807662

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The disaggregation reversal documented: under equivalent gpu resources the halved per-gpu batch size already removes most interference — the transfer cost then makes splitting net-negative. Benefits exist only for prefill-heavy traffic on large models. Architectural fashion is not evidence; traffic shape decides.
