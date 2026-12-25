# Wave: entry 1824 (2026-12-25)

## 1824. frequency inversion: the linux scheduler places newly active threads on idle cores that take dozens to hundreds of milliseconds to reach high frequency, just as an already-hot core goes idle — measured scheduler pathology — https://files.usenix.org/s3fs-public/cdn/atc20-gouicem.pdf
- Grade: A (peer-reviewed systems measurement)
- Bucket: cpu-frequency. The mechanism behind bursty-workload governor harm identified at os level: frequency ramp latency interacts with thread placement to systematically invert — work lands on cold cores while hot cores drain. Repeated inversion measurable across 60 applications. This is the strongest mechanism-level evidence yet for the cpugov experimental target's premise: interactive inference bursts hit cold-core ramp latency precisely when responsiveness matters, and the scheduler cannot see frequency state when placing threads.
