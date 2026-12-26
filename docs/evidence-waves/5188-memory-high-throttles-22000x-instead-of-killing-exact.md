# Wave: entry 5188 (2026-12-26)

## 5188. a workload under memory high slows median operations from 0.277ms to 6216ms a 22000x throttle instead of being killed making soft limits worse than oom for latency sensitive work — measurement — https://dev.to/devopsdaily/cgroup-v2-memoryhigh-throttles-memorymax-kills-measured-on-a-host-without-swap-38m1

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The memory high trap exact: soft memory limits throttle processes into near death rather than killing them making limits latency-catastrophic — measured. negative class hardened.
