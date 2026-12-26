# Wave: entry 3188 (2026-12-26)

## 3188. frequency transition delays of 10-23ms are comparable to decode iteration timescales: instantaneous downshift would save 19.1 percent energy but accounting for transition delay reduces it to 6.9 — measurement — https://arxiv.org/html/2611.41045

- Grade: A- (peer-reviewed measurement)
- Bucket: energy. The dvfs actuation limit quantified: frequency control cannot keep up with iteration-scale workload fluctuations — control latency eats most of the theoretical saving. Explains why static clock ceilings outperform dynamic scaling for inference: the workload changes faster than the actuator. Validates the clock-ceiling-as-insurance design over dynamic-frequency approaches.
