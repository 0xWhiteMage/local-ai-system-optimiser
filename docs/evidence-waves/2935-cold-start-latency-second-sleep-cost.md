# Wave: entry 2935 (2026-12-26)

## 2935. sleep-state performance overhead has two components: transition latency plus cold-start latency warming microarchitectural state — the second is invisible in wake-latency benchmarks — measurement — https://dl.acm.org/doi/10.1145/3674734

- Grade: A- (peer-reviewed measurement)
- Bucket: power. The hidden cost of sleep states identified: waking is not finished when the core resumes — microarchitectural state (predictors, caches, frequency) must warm back up, extending the real latency penalty beyond measured exit latency. Benchmarks measuring only transition latency understate the interactive cost of aggressive idle. Validates the latency-critical posture of keeping shallow states on serving hosts.
