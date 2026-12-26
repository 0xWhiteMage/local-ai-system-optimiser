# Wave: entry 4882 (2026-12-26)

## 4882. linux cfs falls short of addressing memory-related interference from access contention and insufficient cache coverage requiring memory-stall-aware compensation making cpu scheduling memory-blind — measurement — https://doi.org/10.1109/access.2020.2996596

- Grade: A- (peer-reviewed, kernel implementation)
- Bucket: linux-cpu. The scheduler memory blindness: cfs treats memory stalls as cpu demand making interference uncompensated and qos applications victimized — memory-blind. compensation works. not upstream.
