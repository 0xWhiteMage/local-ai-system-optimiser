# Wave: entry 3857 (2026-12-26)

## 3857. frequency-aware scheduler placement improves 23 of 60 applications by over 5 percent — up to 56 percent — by avoiding cold-core frequency inversion: placement and frequency cannot be managed independently — measurement — https://files.usenix.org/s3fs-public/cdn/atc20-gouicem.pdf

- Grade: A- (usenix measurement)
- Bucket: cpugov. The scheduler-frequency coupling quantified at scale: benefits are large but application-dependent with 3 of 60 applications worsening — the correct placement policy is workload-dependent. cpugov frequency management cannot be separated from scheduler behavior. Kernel frequency control is entangled with placement in ways static tuning cannot address.
