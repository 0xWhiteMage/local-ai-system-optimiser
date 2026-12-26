# Wave: entry 3381 (2026-12-26)

## 3381. a 512-token chunk lowers p99 tpot 40.6 percent at a moderate 16.7 percent median ttft increase under production traces: chunk size is a tunable latency balance — measurement — https://spectrumofresearch.com/index.php/sr/article/view/58

- Grade: B+ (controlled trace measurement)
- Bucket: serving. The chunk-size tradeoff quantified: smaller chunks protect decode at prefill cost — the balance point is workload-dependent not universal. Confirms chunking as the decode-interference fix with the price measured. Sarathi-style scheduling sustains 3.7-4x higher load than naive continuous batching under strict slo.
