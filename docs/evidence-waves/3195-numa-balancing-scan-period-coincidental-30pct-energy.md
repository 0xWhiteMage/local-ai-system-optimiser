# Wave: entry 3195 (2026-12-26)

## 3195. numa balancing scan periods of 1-60 seconds versus millisecond-scale workload phases make placement observations coincidental: memory gets ping-ponged and disabling it saves 30 percent energy — measurement — https://arxiv.org/abs/2607.22275

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The automatic-placement mechanism failure nailed: the observation timescale is orders of magnitude slower than the workload timescale — decisions are made on effectively random samples. Automatic numa balancing cannot serve phase-changing workloads correctly by construction. Validates the numa read-only posture: placement must be deliberate because automation observes too slowly.
