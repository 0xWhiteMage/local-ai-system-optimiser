# Wave: entry 3462 (2026-12-26)

## 3462. switching to continuous batching raises throughput 2.6x and cuts p99 ttft 58.6 percent while median timings barely move: the entire benefit locates in the tail — measurement — https://spectrumofresearch.com/index.php/sr/article/download/58/58/119

- Grade: B+ (controlled trace measurement)
- Bucket: serving. The batching benefit decomposition: iteration-level scheduling does not make requests faster it makes them not wait — the gain is queue elimination not execution speed. Median-based evaluation would miss the entire effect. Validates tail-metric benchmarking for serving comparisons.
