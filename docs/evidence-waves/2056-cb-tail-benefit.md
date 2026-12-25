# Wave: entry 2056 (2026-12-25)

## 2056. continuous batching benefit lives entirely in the tail: throughput 2.6x and p99 ttft down 58.6 percent while medians barely move — production-trace measurement — https://spectrumofresearch.com/index.php/sr/article/download/58/58/119
- Grade: A- (controlled production-trace measurement)
- Bucket: serving-config. Where continuous batching's value actually is: tail latency and capacity, not median experience. Static batching's head-of-line blocking dominates the 99th percentile only. For single-user hosts, batching is irrelevant — the entire benefit is concurrency-shaped. Capacity planning using medians misleads; the tail is where scheduling pays.
