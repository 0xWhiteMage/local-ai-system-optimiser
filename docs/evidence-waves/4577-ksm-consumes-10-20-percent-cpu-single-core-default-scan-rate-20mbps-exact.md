# Wave: entry 4577 (2026-12-26)

## 4577. ksm typically consumes between 10-20 percent cpu on a single cpu core for the default scanning rate of 20mb/s making memory deduplication a permanent background tax — measurement — https://homes.luddy.indiana.edu/prateeks/papers/Singleton.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The ksm scan cost exact: default scanning burns a fifth of a core continuously making dedup a guaranteed cpu cost regardless of whether sharing opportunities exist — ksm costs 10-20 percent cpu. Permanent tax. Scan-rate-proportional.
