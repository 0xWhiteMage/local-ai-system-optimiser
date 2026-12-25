# Wave: entry 2246 (2026-12-25)

## 2246. linux dirty-page writeback uses idle-instead-of-direct-reclaim since 3.10: dirtier processes throttled rather than stalled synchronously — kernel mechanism analysis — https://arxiv.org/pdf/2306.05701
- Grade: A- (kernel mechanism analysis)
- Bucket: memory-management. The dirty-writeback mechanism modernized: the post-3.10 design throttles the dirtier rather than stalling in reclaim — but throttling is still a latency cost. The dirty-ratio sysctl tradeoffs documented in earlier entries operate within this structure. Model-download and checkpoint-write workloads hit these paths; inference itself rarely dirtys enough to matter.
