# Wave: entry 3308 (2026-12-26)

## 3308. memory fragmentation correlates with memory pressure not uptime: machines rebooted days before are as fragmented as long-uptime machines — rebooting is unreliable as fragmentation control — measurement — https://pages.cs.wisc.edu/~markm/papers/dissertation.pdf

- Grade: A- (peer-reviewed fleet measurement)
- Bucket: linux-memory. The fragmentation cause inverted: background processes like logging and virus scans fragment small machines within days while busy hpc machines stay contiguous for years. Reboot does not fix fragmentation because the cause is allocation pressure not time. Explains why freshness-based benchmarking misses fragmentation: the variable is workload history not wall-clock uptime.
