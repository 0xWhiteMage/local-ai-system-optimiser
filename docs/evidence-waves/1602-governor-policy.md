# Wave: entry 1602 (2026-12-24)

## 1602. cpu frequency governors implement distinct control policies: conservative hysteresis versus proportional scaling with overshoot factors, and the sampling period spans microseconds to milliseconds — dvfs analysis — https://doi.org/10.1109/islped58423.2023.10244398
- Grade: A- (peer-reviewed analysis)
- Bucket: cpu-frequency. Governor behavior is policy-specific arithmetic: ondemand maps utilization linearly, schedutil applies a 1.25x overshoot factor, conservative moves stepwise through a hysteresis band — the same workload produces different frequency trajectories per governor. The sampling period itself (microseconds to milliseconds) determines whether a burst is even visible to the controller. Frequency behavior cannot be reasoned about independently of the governor in force — corroborating the cpugov experimental target's premise.
