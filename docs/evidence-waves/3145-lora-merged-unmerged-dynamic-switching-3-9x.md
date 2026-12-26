# Wave: entry 3145 (2026-12-26)

## 3145. merged versus unmerged lora inference optimum flips with request skewness: dynamic switching improves latency up to 3.9x over either static choice — measurement — https://www.usenix.org/system/files/osdi24-wu-bingyang.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: serving. Another no-universal-answer replication inside adapter serving: the compute-optimal inference mode depends on the instantaneous workload mixture — neither static choice dominates. Runtime adaptation beats configuration, replicating the batch-plateau and backend-choice findings at the adapter layer. Serving decisions must be made continuously, not at deploy time.
