# Wave: entry 3699 (2026-12-26)

## 3699. numa balancing scans at most 2.5gb per second meaning one pass over a 26gb process takes 10-60 seconds: memory access information is minutes stale by construction on large processes — mechanism — https://arxiv.org/abs/2612.28865

- Grade: B+ (kernel mechanism analysis)
- Bucket: numa. The scan-rate staleness documented: the corrective system operates on information that is up to a minute old for inference-scale memory footprints — migration decisions chase a moving target. Scan rate must stay low because every hinting fault costs the application. Telemetry cost and freshness are fundamentally opposed.
