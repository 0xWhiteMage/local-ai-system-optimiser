# Wave: entry 4723 (2026-12-26)

## 4723. cache misses cause 3.8x more tokens to be prefilled than truly unique input because human reading thinking and typing delays exceed eviction time making prefix cache eviction policy the hidden prefill cost determinant — measurement — https://tracelab.cs.washington.edu/paper.pdf

- Grade: B+ (controlled measurement, production traces)
- Bucket: serving. The eviction-latency interaction: cache lifetime tuned shorter than human think-time destroys 3.8x the prefill work making eviction policy not capacity the reuse determinant — human-paced eviction. policy-determined. 3.8x waste.
