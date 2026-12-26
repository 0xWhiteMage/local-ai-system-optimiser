# Wave: entry 4109 (2026-12-26)

## 4109. kv thrashing leaves more than a fifth of requests stalled over a minute as preempted requests repeatedly lose and recover state producing little output: preemption cycles are metastable — measurement — https://arxiv.org/abs/2611.20106

- Grade: A- (controlled measurement)
- Bucket: serving. The preemption metastability documented: repeated preemption-recovery cycles consume capacity without producing output making preemption itself a throughput-destroying trap state — preemption is not free recovery it is compounding waste. Preemption can be a trap. Eviction cycles are capacity destruction.
