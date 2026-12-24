# Wave: entry 1328 (2026-12-24)

## 1328. bfq costs 0.43-0.63x of none throughput on fast storage — fairness mechanisms are throughput taxes on nvme — storage stack comparison — https://doi.org/10.1145/3578353.3589545
- Grade: A (peer-reviewed controlled measurement)
- Bucket: io-scheduling. Every I/O scheduler measurably hurts throughput on fast NVMe — BFQ worst at 43-63% of unscheduled throughput — because fair-queueing work is pure overhead when the device is fast enough to service everything immediately. Desktop-oriented fairness defaults are wrong for inference machines: model-load and cache paths pay the tax with zero fairness benefit.
