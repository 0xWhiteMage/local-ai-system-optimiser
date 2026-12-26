# Wave: entry 4817 (2026-12-26)

## 4817. deflecting prefill work onto underutilized decode nodes as chunked prefill reduces p95 ttft up to 81 percent and raises slo attainment 79 percent because decode pools idle while prefill queues — measurement — https://arxiv.org/html/2607.02043

- Grade: B+ (controlled measurement, production traces)
- Bucket: serving. The disaggregation asymmetry fix: decode nodes sit idle during prefill bursts making rigid pool separation wasteful — 81% tail improvement available. elasticity wins. static partitioning wrong.
