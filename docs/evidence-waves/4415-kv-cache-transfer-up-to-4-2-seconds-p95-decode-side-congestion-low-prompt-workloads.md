# Wave: entry 4415 (2026-12-26)

## 4415. kv cache transfer latency reaches up to 4.2 seconds at p95 for low-prompt workloads driven by decode-side congestion not prefill queuing — measurement — https://arxiv.org/html/2607.02043v1

- Grade: A- (controlled measurement, production traces)
- Bucket: serving. The transfer bottleneck inversion documented: decode congestion not prefill compute dominates ttft for many workloads making disaggregation benefit transfer-path-dependent — transfer dominates. Decode congests. Compute is minor.
