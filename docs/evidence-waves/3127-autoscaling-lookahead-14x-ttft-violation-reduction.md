# Wave: entry 3127 (2026-12-26)

## 3127. startup-delay lookahead is the single largest autoscaling factor for llm serving: 14x reduction in ttft violations because replicas take 2-10 minutes to load weights — decomposed measurement — https://www.computer.org/csdl/proceedings-article/cloudcom/2026/463500a125/2lzk0YMFQsM

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The scaling-lag economics decomposed: reactive scaling is structurally late because actuation delay exceeds burst duration — the model loading time documented in earlier entries becomes an availability property, not just a startup cost. Capacity responsiveness is bounded by weight loading speed. Another reason loading-path optimization matters beyond convenience.
