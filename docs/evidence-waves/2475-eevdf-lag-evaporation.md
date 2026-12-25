# Wave: entry 2475 (2026-12-25)

## 2475. eevdf fairness broken by lag evaporation: high io depth threads receive up to 1.35x cpu time at identical priority — mechanism documented — sigcomm analysis — https://www.cs.virginia.edu/~ktq4vj/files/SIGCOMM_Understand_Latency.pdf
- Grade: A (sigcomm peer-reviewed)
- Bucket: cpu-scheduler. The default linux scheduler has a measurable fairness defect: sleep-wakeup cycles collapse lag accounting — bursty workloads get unearned cpu share. Inference servers are exactly the frequent-sleep workload class. Scheduler behavior differences between kernel versions are real and unmeasured in most deployments — kernel version is a performance variable again.
