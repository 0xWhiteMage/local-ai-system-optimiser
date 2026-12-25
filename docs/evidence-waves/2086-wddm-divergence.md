# Wave: entry 2086 (2026-12-25)

## 2086. consumer-gpu capacity failure is latency divergence not oom: wddm transparent paging means no error ever fires — decode degrades 9-16x post-collapse while vram plateaus at 96 percent — controlled scan — https://kth.diva-portal.org/smash/get/diva2:2109971/FULLTEXT01.pdf
- Grade: A- (controlled systematic scan)
- Bucket: gpu-memory. The silent-degradation failure mode documented precisely: on windows the os transparently pages gpu memory, so oversubscription never errors — it just multiplies latency by an order of magnitude. Matches the zram-oom-never-fires evidence pattern: systems designed to be resilient fail silently instead. The detection signal must be performance degradation, not error states — a monitoring trap on exactly the hobbyist hardware most common in local inference.
