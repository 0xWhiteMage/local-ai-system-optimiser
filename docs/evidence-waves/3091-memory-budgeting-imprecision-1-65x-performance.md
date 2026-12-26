# Wave: entry 3091 (2026-12-26)

## 3091. imprecise os memory budgeting reduces performance 1.65-2.05x while misestimating application memory requirements up to 25x: rss-based accounting fundamentally mismatches working sets — measurement — https://par.nsf.gov/servlets/purl/10358304

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The measurement-infrastructure failure quantified: the os cannot precisely measure what applications need, so all downstream capacity decisions inherit the error — rss is a poor proxy for working set. Explains why memory-related incidents surprise operators: the observability is structurally wrong, not just unmetered. Memory capacity management is limited by measurement, not policy.
