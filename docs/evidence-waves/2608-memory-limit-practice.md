# Wave: entry 2608 (2026-12-25)

## 2608. memory limit deployment practice: size memorymax from measured peak plus margin, oom score adjust minus 500 not minus 1000, memoryhigh rarely useful for latency critical services — operational guidance — https://hftlie.com/ch32/
- Grade: B+ (operational guidance)
- Bucket: containers. Production memory containment practice documented: unkillable services turn leaks into unrecoverable cgroups — protection must be partial. Measured peak sizing beats estimation. memoryhigh is wrong for latency critical work because slowing is not graceful — the throttle mechanism is inappropriate where latency matters, hard limits with headroom are cleaner. Supports the project's memory measurement emphasis.
