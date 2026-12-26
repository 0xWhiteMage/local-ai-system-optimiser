# Wave: entry 3965 (2026-12-26)

## 3965. linux scheduler invariant is often broken: cores stay idle for seconds while ready threads wait causing 14-23 percent throughput decreases — measurement — https://www.cs.utexas.edu/~venkatar/sys_perf_analysis/linux-wasted-cores.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-cpu. The scheduler bug class documented: the basic invariant of scheduling is violated in production-relevant scenarios — load balancing logic has correctness gaps not just tuning issues. Cpu utilization can be lost to scheduler mechanics. Scheduler behavior is not guaranteed sensible.
