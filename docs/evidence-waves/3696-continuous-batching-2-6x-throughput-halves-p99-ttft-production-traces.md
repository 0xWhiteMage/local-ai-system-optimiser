# Wave: entry 3696 (2026-12-26)

## 3696. continuous batching raises sustained throughput from 4.2 to 11.0 requests per second while lowering p99 ttft from 2150 to 890ms versus static batching on production azure traces — measurement — https://spectrumofresearch.com/index.php/sr/article/download/58/58/119

- Grade: B+ (controlled measurement production traces)
- Bucket: serving. The continuous-batching gain quantified on real workloads: iteration-level scheduling improves both throughput and tail latency simultaneously because static batching wastes capacity waiting for the slowest request — the win is structural not tuned. Chunked prefill exposes a tunable balance of 40 percent tpot improvement for 17 percent ttft cost. Scheduling policy dominates hardware.
