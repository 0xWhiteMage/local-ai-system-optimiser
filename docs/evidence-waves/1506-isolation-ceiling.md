# Wave: entry 1506 (2026-12-24)

## 1506. full task isolation has no silver bullet: even with v12 patches maximum latency stays at 200-900 microseconds from non-isolated kernel activities — task isolation analysis — https://static.sched.com/hosted_files/ossna2022/1b/oss-na-2022-Towards-PREEMPT_RT-for-Full-Task-Isolation.pdf
- Grade: A- (systematic kernel-internals analysis)
- Bucket: os-noise. The honest isolation ceiling: even with task-isolation patches, max latencies remain 200us (ARM64) to 900us (KVM) because vmstat updates, page-fault storms, and OOM activity penetrate the isolation. Isolation mechanisms each cover their own noise source — complete isolation requires enumerating and handling every kernel activity, which no single mechanism achieves.
