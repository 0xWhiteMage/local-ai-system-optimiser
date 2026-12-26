# Wave: entry 3808 (2026-12-26)

## 3808. the linux scheduler creates frequency inversion by placing newly active threads on idle cores that take dozens to hundreds of milliseconds to reach high frequency just before already-fast cores become idle — measurement — https://files.usenix.org/s3fs-public/cdn/atc20-gouicem.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: cpugov. The scheduler-frequency interaction documented at usenix: cpufreq transitions cost 38-272 microseconds each and the scheduler is frequency-blind so thread placement systematically lands work on cold cores — bursty inference workloads hit this constantly. Fixing placement improves some applications 56 percent. Frequency management cannot be separated from scheduling. cpugov complexity evidence strengthened.
