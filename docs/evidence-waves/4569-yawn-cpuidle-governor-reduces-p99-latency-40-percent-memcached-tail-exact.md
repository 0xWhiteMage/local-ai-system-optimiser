# Wave: entry 4569 (2026-12-26)

## 4569. yawn idle-state governor reduces the 99th latency percentile of memcached requests by up to 40 percent by mitigating c-state wake latency making idle-state selection a tail-latency variable — measurement — https://www.cs.jhu.edu/~erfan/files/yawn.pdf

- Grade: B+ (controlled measurement, SIGOPS)
- Bucket: linux-power. The cpuidle tail-latency link quantified: deep sleep states cost tail latency even when average latency is unaffected making latency-sensitive workloads want shallow c-states — c-states cost p99 40 percent. Tail not mean. Validates linuxpower caution.
