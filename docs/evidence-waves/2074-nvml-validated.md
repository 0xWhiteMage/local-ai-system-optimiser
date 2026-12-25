# Wave: entry 2074 (2026-12-25)

## 2074. nvml power measurement validated below 5 percent deviation from external meters: 10hz sampling costs under 1 percent integrated energy error — methodology validation — https://arxiv.org/html/2604.09048v1
- Grade: A- (methodology validation)
- Bucket: measurement. A counterpoint sharpening the nvml-error evidence: at integration timescales (seconds) nvml is accurate within 5 percent — the earlier 95-percent-error finding was at sub-100ms sampling. Both correct: nvml is fine for per-token energy over seconds, useless for millisecond transients. The sampling-rate interaction is the lesson — a sensor's accuracy is a function of what you measure with it.
