# Wave: entry 1536 (2026-12-24)

## 1536. real-time preemption costs throughput across most system categories: determinism and throughput are structurally opposed — preempt-rt measurement — https://static.lwn.net/lwn/images/conf/rtlws11/papers/proc/p19.pdf
- Grade: B+ (controlled cross-category benchmark)
- Bucket: kernel-config. The RT tradeoff measured: PREEMPT_RT degrades throughput across most LMBench categories while improving worst-case latency — determinism is purchased with average performance. Inference serving faces this choice explicitly: tail latency matters for interactive serving, throughput for batch. The kernel preemption model is a compile-time commitment to one side of the tradeoff.
