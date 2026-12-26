# Wave: entry 3709 (2026-12-26)

## 3709. ttft and tbt remain nearly flat at low load then shoot upward abruptly at high load: the cliff-like transition makes proportional scaling impossible requiring negative-feedback control — measurement — https://arxiv.org/abs/2508.19559

- Grade: B+ (production measurement)
- Bucket: serving. The latency-signal nonlinearity documented in production: capacity indicators that move only at the cliff provide no warning before saturation — autoscaling needs leading indicators not trailing ones. Production clusters abandoned hardware metrics for this reason. Operational tooling must use queue depth and preemption rate.
