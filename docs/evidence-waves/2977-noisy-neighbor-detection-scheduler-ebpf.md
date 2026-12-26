# Wave: entry 2977 (2026-12-26)

## 2977. noisy neighbors detectable through scheduler instrumentation: scheduling latency and preemption frequency reveal interference without workload profiles — ebpf-based detection — https://dl.acm.org/doi/10.1145/3676151.3719376

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. Interference is observable from the victim side: scheduler metrics expose noisy neighbors even when their resource usage is invisible — detection precedes mitigation. For inference serving, unexplained latency variance has a measurable signature in preemption frequency. Another candidate class of read-only detection: interference telemetry without mutation.
