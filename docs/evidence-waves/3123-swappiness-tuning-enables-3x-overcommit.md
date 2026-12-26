# Wave: entry 3123 (2026-12-26)

## 3123. tuning per-container swappiness enables about 3x memory overcommitment before thrashing hurts performance: the reclaim-behavior knob changes capacity economics measurably — controlled measurement — https://doi.org/10.1109/cloud.2017.33

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The swappiness capacity leverage documented: reclaim policy determines how far memory can be oversubscribed before nonlinear collapse — the knob is a capacity multiplier in containerized deployment. Complicates the read-only posture slightly: the evidence that swappiness matters is strong, but the correct value remains workload-dependent. Positive evidence for the knob existing; no evidence for a universal value.
