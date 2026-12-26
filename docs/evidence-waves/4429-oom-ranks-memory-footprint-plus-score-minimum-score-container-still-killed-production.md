# Wave: entry 4429 (2026-12-26)

## 4429. production containers can still be killed by oom killer even with minimum oom score because the kernel ranks processes by both memory footprint and oom score — production analysis — https://doi.org/10.1145/3361525.3361534

- Grade: B+ (production analysis)
- Bucket: linux-memory. The oom protection failure documented: administrative scores cannot override memory footprint making large-memory inference processes structurally vulnerable regardless of protection — scores are advisory. Footprint dominates. Protection is weak.
