# Wave: entry 2057 (2026-12-25)

## 2057. chunked prefill size is a three-way tradeoff with no single best value: 512 chunk cuts p99 tpot 40 percent but costs 16.7 percent median ttft — throughput peaks at 1024 — production-trace sweep — https://spectrumofresearch.com/index.php/sr/article/download/58/58/119
- Grade: A- (controlled sweep)
- Bucket: serving-config. Even within one engine's configuration space, optima are objective-dependent: streaming smoothness, first-token speed, and throughput each peak at different chunk sizes. The correct value follows from which timing the deployment protects — workload-dependent configuration at the finest grain yet documented.
