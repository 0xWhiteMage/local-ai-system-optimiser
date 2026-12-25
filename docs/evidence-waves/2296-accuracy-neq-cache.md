# Wave: entry 2296 (2026-12-25)

## 2296. expert prediction accuracy does not equal cache performance: score-based prefetching beats top-k despite lower accuracy — measurement — https://proceedings.mlr.press/v306/hoang26d.html
- Grade: A- (systematic measurement)
- Bucket: inference-architecture. The metrics-mismatch lesson in moe prefetching: optimizing the wrong objective (prediction accuracy) loses to optimizing the real one (bandwidth utilization). Adaptive per-layer prefetch counts beat fixed thresholds. A general measurement principle: proxy metrics diverge from end metrics — validate against what you actually care about.
