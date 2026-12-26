# Wave: entry 3687 (2026-12-26)

## 3687. tensor parallelism reduces both ttft and tpot by dedicating more compute per pass while pipeline parallelism processes concurrent batches without reducing individual latency: the parallelisms serve different goals — measurement — https://arxiv.org/html/2603.05692

- Grade: B+ (controlled measurement)
- Bucket: distributed. The tp-pp functional distinction documented: tp is a latency technique pp is a throughput technique — choosing between them requires knowing which resource is scarce. Tp8 achieves 3.6x faster prefill than tp2. Parallelism selection is a latency-versus-throughput decision not a scaling decision.
