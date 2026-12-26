# Wave: entry 3533 (2026-12-26)

## 3533. single-process benchmarking tools inject 8 milliseconds to 58 seconds of artificial latency at high request rates because the measuring event loop itself becomes the bottleneck: measurement overhead contaminates the measurement — measurement — https://arxiv.org/html/2605.24217

- Grade: B+ (controlled measurement)
- Bucket: measurement. The observer effect quantified in llm benchmarking: at production request rates the tool measuring latency adds more latency than the system being measured — published benchmarks at high qps may be self-portraits. Multi-process harnesses reduce the artifact 100x. Another measurement-validity replication: infrastructure shapes results.
