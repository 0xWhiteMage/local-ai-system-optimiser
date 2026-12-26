# Wave: entry 2964 (2026-12-26)

## 2964. cpu isolation best practices require governor plus isolation plus rcu callback offload plus nohz-full plus moving kernel threads and irqs together: measured os noise reduction is a system configuration not a single flag — kernel measurement — https://doi.org/10.1109/tc.2022.3187351

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-scheduler. The compositionality requirement documented: each noise source needs its own mechanism and the mechanisms only work together — five configurations deep. Explains why single-tunable isolation guides fail in production: the noise floor is set by the worst remaining source, not the average improvement. Latency-critical configuration is all-or-nothing.
