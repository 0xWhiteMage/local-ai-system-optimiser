# Wave: entry 2476 (2026-12-25)

## 2476. eevdf improves tail latencies but regresses medians in low latency applications: tradeoff not strict improvement — measured evaluation — https://liu.diva-portal.org/smash/get/diva2:1884324/FULLTEXT01.pdf
- Grade: B+ (controlled evaluation)
- Bucket: cpu-scheduler. The eevdf tradeoff quantified: better tails, worse medians — the scheduler change is a distribution shift, not an improvement. Whether the kernel upgrade helps depends on which percentile you serve. Latency-percentile-dependent outcomes again: no universal answer even for a kernel-default decision.
