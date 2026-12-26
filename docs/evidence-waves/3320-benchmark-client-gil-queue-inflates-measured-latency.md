# Wave: entry 3320 (2026-12-26)

## 3320. python benchmark clients are single-threaded queueing systems that inflate measured latency as load approaches client capacity: the benchmark measures itself — analysis — https://arxiv.org/abs/2605.24217

- Grade: A- (peer-reviewed analysis)
- Bucket: measurement. The client-side bias formalized: asyncio event loops are m/g/1 queues — as aggregate token arrival approaches deserialization capacity latency explodes inside the benchmark not the server. Reported ttft includes client queue wait. Explains irreproducible serving comparisons at high load: vllm sglang and inferencex all share the single-process architecture. Serving benchmarks need multiprocess or native clients.
