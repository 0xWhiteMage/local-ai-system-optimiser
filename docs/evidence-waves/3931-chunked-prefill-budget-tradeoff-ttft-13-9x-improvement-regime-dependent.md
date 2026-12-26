# Wave: entry 3931 (2026-12-26)

## 3931. chunked prefill budget selection trades ttft against decode throughput with ttft p95 improving up to 13.9x: the correct chunk size is regime-dependent on memory pressure and load — measurement — https://doi.org/10.1145/3857383

- Grade: B+ (controlled measurement)
- Bucket: serving. The chunk-size tuning quantified: smaller chunks protect decode latency while larger chunks maximize throughput — the optimum shifts with memory pressure regime making static chunk configuration wrong across operating conditions. Scheduling parameters are regime-dependent. Chunk budgets need load-aware selection.
