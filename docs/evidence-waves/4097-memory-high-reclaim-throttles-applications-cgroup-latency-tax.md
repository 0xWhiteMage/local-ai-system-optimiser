# Wave: entry 4097 (2026-12-26)

## 4097. memory.high soft limits trigger reclaim that throttles applications without killing them: cgroup memory control creates a latency tax zone between comfortable and fatal — measurement — https://arxiv.org/abs/2612.33685

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The memory.high throttle zone documented: soft memory limits impose continuous reclaim pressure degrading application performance without the clarity of oom making soft limits a hidden latency cost — memory.high is a degradation dial not a protection. Soft limits are soft degradation. Cgroup memory control is throttle-first.
