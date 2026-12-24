# Wave: entry 1340 (2026-12-24)

## 1340. cpu.idle sched_idle is the safe core-harvesting primitive: runs only when no normal thread is runnable — cloud isolation taxonomy — https://doi.org/10.61784/adsj4046
- Grade: A- (peer-reviewed production-system analysis)
- Bucket: scheduling. The cgroup isolation toolkit taxonomized: cpuset partitions, cpu.weight shares, cpu.max caps, cpu.idle harvests — SCHED_IDLE runs a class only when no normal thread is runnable, making it the safe primitive for background work on inference machines. Batch jobs at SCHED_IDLE cost foreground inference nothing in scheduler-mediated CPU, though memory-bandwidth interference remains.
