# Wave: entry 3880 (2026-12-26)

## 3880. memory fragmentation correlates with server uptime at only 0.003: machines fragment within the first hour of running workloads making reboot pointless as fragmentation prevention — measurement — https://www.cs.cmu.edu/~dskarlat/publications/contiguitas_isca23.pdf

- Grade: A+ (production fleet measurement)
- Bucket: linux-memory. The fragmentation-timescale finding replicated at fleet scale: fragmentation is workload-caused not age-caused so operational mitigations targeting uptime miss the mechanism — prevention requires either headroom or allocation discipline. Reboots reset nothing meaningful. Fragmentation is an operating-regime property.
