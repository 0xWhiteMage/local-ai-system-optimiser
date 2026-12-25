# Wave: entry 2449 (2026-12-25)

## 2449. dvfs holds maximum frequency after inference load on a100 indefinitely: 20w above minimum with zero work — triton measurement — https://foci.uw.edu/papers/cal23-gpupower.pdf
- Grade: A- (measurement)
- Bucket: power-management. Independent replication of the idle-frequency ratchet: rtx 6000 reverts after 20 seconds but a100 never reverts while the context lives — behavior is gpu-generation-dependent. Idle power waste varies by hardware: the universal claim fails again, but the mechanism family is consistent. Frequency-ramp latency is nanoseconds per the paper, so the ratchet is unnecessary — cloud-scale waste.
