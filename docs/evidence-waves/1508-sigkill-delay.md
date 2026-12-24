# Wave: entry 1508 (2026-12-24)

## 1508. userspace oom killing has a delayed-sigkill problem: victim processes take time to die and release memory requiring a 10 percent threshold to avoid thrashing — oversubscription measurement — https://doi.org/10.1145/3361525.3361534
- Grade: A (peer-reviewed controlled measurement)
- Bucket: memory-pressure. Even proactive killing is slow: the delay between SIGKILL and actual memory release means user-space OOM killers must trigger at thresholds up to 10% of node memory to avoid thrashing. Killing is not instant — dying processes can page-in during termination, worsening the very pressure that triggered the kill. Memory protection systems need headroom margins for kill latency, not just detection latency.
