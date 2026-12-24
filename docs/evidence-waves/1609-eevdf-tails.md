# Wave: entry 1609 (2026-12-24)

## 1609. eevdf improves tail latencies over cfs in measured control-plane workloads but median latencies sometimes regress — kernel scheduler evaluation — https://liu.diva-portal.org/smash/get/diva2:1884324/FULLTEXT01.pdf
- Grade: B+ (systematic evaluation)
- Bucket: scheduling. The kernel version migration continues to matter: EEVDF (default since 6.6) measurably improves tail latency for latency-sensitive workloads versus CFS — but not uniformly; medians occasionally regress. Scheduler generation is another kernel-version-dependent performance variable, and the improvement is tail-selective rather than universal.
