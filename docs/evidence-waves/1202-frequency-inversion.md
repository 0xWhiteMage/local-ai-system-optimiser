# Wave: entry 1202 (2026-12-24)

## 1202. frequency inversion: the linux scheduler places waking threads on idle cores that take dozens-to-hundreds of ms to ramp — usenix atc — https://files.usenix.org/s3fs-public/cdn/atc20-gouicem.pdf
- Grade: A (peer-reviewed, 80-core Xeon case study with scheduler tracing)
- Bucket: frequency-scaling. Frequency inversion measured and named: the scheduler places a newly active thread on an idle core that takes dozens to hundreds of milliseconds to reach high frequency — just before an already-fast core becomes idle. Bursty inference workloads are the canonical victim: the ramping core is always one step behind the migrating thread.
