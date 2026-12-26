# Wave: entry 3843 (2026-12-26)

## 3843. transparent memory offloading saved 20-32 percent of total memory across millions of servers for over a year guided by psi-measured lost work: kernel memory management can be feedback-driven at fleet scale — measurement — https://doi.org/10.1145/3503222.3507731

- Grade: A+ (production fleet year-scale)
- Bucket: linux-memory. The largest-scale validation that memory management can be automated safely when driven by measured pressure rather than static configuration: tmo offloads memory to compressed memory or ssd continuously adjusted by psi feedback — the key architectural point is that automation works when it responds to measurement, while static configuration fails. Validates the measurement-first posture.
