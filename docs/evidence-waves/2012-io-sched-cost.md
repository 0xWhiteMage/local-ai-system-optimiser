# Wave: entry 2012 (2026-12-25)

## 2012. io schedulers add latency cost on fast nvme: none baseline, mq-deadline and kyber plus 6-7 percent, bfq plus 20 — all schedulers hurt throughput 14-47 percent at saturation — systematic measurement — https://www.hotstorage.org/2023/papers/hotstorage23-final1.pdf
- Grade: A (peer-reviewed systematic measurement)
- Bucket: storage-io. The none-for-nvme posture validated with latency breakdowns: every scheduler layer costs microseconds the device doesn't need. Mq-deadline additionally contends a global lock at high thread counts (79.6% of cpu cycles) — a hidden scalability cliff. For inference hosts loading multi-gb models, scheduler overhead is real but small; the readahead evidence dominates loading performance. Scheduler tuning remains marginal — correct as advisory not automation.
