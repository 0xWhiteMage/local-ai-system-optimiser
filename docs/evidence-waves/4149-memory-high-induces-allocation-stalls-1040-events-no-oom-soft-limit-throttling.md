# Wave: entry 4149 (2026-12-26)

## 4149. memory.high alone induces 1040 allocation stall events in 50 seconds without triggering oom: soft memory limits throttle rather than kill creating invisible latency degradation — measurement — https://memcage.hermanity.dev/paper/

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The soft limit throttle quantified: memory.high creates allocation stalls without any visible failure making soft limits a hidden latency source — memory pressure below the kill threshold still costs. Soft limits are silent throttles. Stall without fail.
