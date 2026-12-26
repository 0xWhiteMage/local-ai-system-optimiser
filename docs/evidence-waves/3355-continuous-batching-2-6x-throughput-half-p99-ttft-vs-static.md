# Wave: entry 3355 (2026-12-26)

## 3355. continuous batching raises sustained throughput from 4.2 to 11 requests per second while lowering p99 ttft from 2150 to 890ms versus static batching under production traces — measurement — https://spectrumofresearch.com/index.php/sr/article/download/58/58

- Grade: B+ (controlled trace measurement)
- Bucket: serving. The continuous-batching baseline quantified under realistic load: iteration-level scheduling is the single largest serving configuration win — bigger than chunking or kv block tuning. Confirms engine-level batching design dominates downstream configuration. Static batching wastes most of the hardware.
