# Wave: entry 3872 (2026-12-26)

## 3872. psi rises 12-65 seconds before cpu utilization responds in bursty workloads: kernel saturation signals are leading indicators while utilization metrics are lagging — measurement — https://doi.org/10.1109/iccerec72131.2026.11804927

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. Direct validation of psi as a leading indicator: the sls was breached during the interval between psi rising and the autoscaler reacting — utilization-based monitoring is structurally too slow. Pressure measurement precedes saturation visible in conventional metrics. The psi detection shipped in the doctor watches the right signal with timing evidence.
