# Wave: entry 2040 (2026-12-25)

## 2040. nvfp4 decode gain matches byte ratio exactly on gb10: 1.32x smaller weights yield 1.29-1.34x throughput across workload shapes — the bandwidth-proportionality confirmed on target hardware — controlled measurement — https://gpuwerk.com/dgx-spark/guides/dgx-spark-quantization-speed/
- Grade: A- (controlled measurement on gb10, cross-workload)
- Bucket: gb10-platform. Clean confirmation that decode scales with weight bytes on the target hardware: the speedup ratio matches the size ratio within noise across input/output shapes — when the mechanism is pure bandwidth, the arithmetic is exact. Also quantifies ttft improvement 19 percent. Note this is at 16 concurrent — the batch-1 latency-floor evidence means single-stream gains are smaller, and indeed the single-stream measurement shows the two 4-bit builds statistically tied. The benefit is concurrency-mediated.
