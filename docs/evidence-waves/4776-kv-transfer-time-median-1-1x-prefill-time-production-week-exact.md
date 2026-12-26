# Wave: entry 4776 (2026-12-26)

## 4776. in alibaba production traces the hourly mean kv transfer time is a median 1.10 times the prefill time over a full week because whole contexts move while only new tokens prefill — production measurement — https://arxiv.org/html/2610.18444

- Grade: A (production trace measurement)
- Bucket: serving. The transfer dominance measured: kv movement costs more time than the prefill computation itself in production making transfer not compute the disaggregation bottleneck — transfer exceeds compute. network-bound. measured in production.
