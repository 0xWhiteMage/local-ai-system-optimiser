# Wave: entry 3201 (2026-12-26)

## 3201. the ondemand governor satisfies latency slos for only 18.1 percent of memcached requests while the performance governor satisfies 99.86 percent: frequency ramp latency dominates burst response — measurement — https://dl.acm.org/doi/fullHtml/10.1145/3466752.3480098

- Grade: A (peer-reviewed measurement)
- Bucket: cpu-frequency. The governor-latency coupling quantified extremely: dynamic frequency scaling fails latency-critical workloads not by degrees but categorically — ramp time is longer than the request. The strongest cpugov evidence yet for bursty request-driven workloads: interactive inference serving has the same shape. Frequency must be provisioned before the burst, not in response to it.
