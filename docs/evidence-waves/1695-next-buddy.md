# Wave: entry 1695 (2026-12-24)

## 1695. linux 6.19 next_buddy scheduler feature measurably harms server workloads: apache more pronounced than nginx, disabling it restores throughput — phoronix revisit — https://www.phoronix.com/review/linux-619-next-buddy/5
- Grade: B+ (controlled cross-kernel benchmarks)
- Bucket: scheduler. Scheduler features ship with regressions that survive release: NEXT_BUDDY measurably degraded HTTP server throughput in 6.19, and the regression was configuration-reversible rather than inherent. Corroborates the kernel-operations-slowing longitudinal finding — new scheduler heuristics need measurement, not trust.
