# Wave: entry 4256 (2026-12-26)

## 4256. continuous batching raises sustained throughput from 4.2 to 11.0 requests per second (2.6x) while lowering p99 ttft from 2150 to 890ms: continuous batching is a massive throughput and latency win — measurement — http://spectrumofresearch.com/index.php/sr/article/view/58

- Grade: A- (controlled measurement, production traces)
- Bucket: serving. The continuous batching benefit quantified: continuous batching simultaneously doubles throughput and halves tail latency making it a strict improvement over static batching — continuous batching wins. Both throughput and latency. No tradeoff exists.
