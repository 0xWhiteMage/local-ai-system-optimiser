# Wave: entry 3465 (2026-12-26)

## 3465. standard pytorch allocates weights without numa topology awareness causing substantial cross-socket traffic: enforcing locality yields up to 2.63x prefill speedup on multi-socket cpus — measurement — https://arxiv.org/html/2611.07105v1

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The framework numa-blindness quantified: default allocation ignores socket affinity entirely — the fix is compiler-level sharding not os tuning. Replicates the application-level-beats-os-level finding at 2.6x magnitude for cpu inference. Placement belongs to whoever knows the access pattern.
