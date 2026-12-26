# Wave: entry 4521 (2026-12-26)

## 4521. continuous batching raises sustained throughput from 4.2 to 11.0 requests per second while lowering p99 time-to-first-token from 2150 to 890 milliseconds representing simultaneous throughput and latency improvement — production measurement — https://spectrumofresearch.com/index.php/sr/article/view/58

- Grade: A- (production trace measurement)
- Bucket: serving. The continuous batching strict win replicated: throughput doubles while tail latency halves making iteration-level scheduling a pure improvement — batching wins both ways. 2.6x throughput. Half latency. No tradeoff.
