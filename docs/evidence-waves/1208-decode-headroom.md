# Wave: entry 1208 (2026-12-24)

## 1208. decode bandwidth utilization averages only 65-75 percent within a step; disjoint-sm co-running memory traffic costs 21-51 percent p99 — Edro — https://arxiv.org/html/2612.16178
- Grade: A- (peer-reviewed-preprint, 200kHz hardware-counter sampling)
- Bucket: memory-contention. Decode bandwidth fluctuates at microsecond scale — averaging 65-75% with 25-35% transient headroom — yet co-locating memory traffic on completely disjoint SMs still degrades P99 by 21-51% because the shared memory controller arbitrates blindly. Compute partitioning (SM isolation) does NOT insulate against memory traffic: bandwidth is the true shared resource no SM-level partition can protect.
