# Wave: entry 3594 (2026-12-26)

## 3594. at maximum batch size more than 50 percent of gpu cycles remain idle due to data fetching delays with xformers exceeding 80 percent: attention implementation memory efficiency determines large-batch utilization — measurement — https://arxiv.org/html/2503.08311v1

- Grade: B+ (controlled measurement)
- Bucket: inference-physics. The idle-cycle magnitude quantified: most potential compute time is wasted waiting for memory even on h100-class hardware — kernel memory efficiency not compute capability limits batch scaling. Attention implementation choice is a throughput decision at scale. The memory wall expresses as idle silicon.
