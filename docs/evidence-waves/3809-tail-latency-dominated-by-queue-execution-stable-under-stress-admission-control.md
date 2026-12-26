# Wave: entry 3809 (2026-12-26)

## 3809. tail latency growth is dominated by pre-execution queueing while execution remains stable: cutting load to one quarter reduces pre-execution p99 from 579 to 17 seconds while execution p99 changes only 18 to 17.5 — measurement — https://doi.org/10.1109/icws72778.2026.00129

- Grade: B+ (production trace measurement)
- Bucket: serving. The latency decomposition validated in production agentic services: total p99 rises 21 to 165 seconds almost entirely from queue growth — execution time is not the problem so execution optimization is not the fix. Admission control and capacity are the primary levers. Inference latency problems are operations problems.
