# Wave: entry 2870 (2026-12-26)

## 2870. continuous batching raises throughput 4.2 to 11 requests per second while halving p99 ttft: chunk size 512 trades 40.6 percent p99 tpot improvement for 16.7 percent median ttft cost — tunable balance quantified on production traces — https://spectrumofresearch.com/index.php/sr/article/download/58/58/119

- Grade: B+ (controlled measurement on production traces)
- Bucket: serving. The scheduling tradeoff quantified as an operating curve: continuous batching is unambiguously better than static, but chunk sizing is a tunable latency balance — bigger chunks help throughput, smaller chunks help decode latency, and the right point depends on the slo mix. Serving configuration is operating-point selection on a measured frontier, not optimization toward a single best.
