# Wave: entry 9884 (2026-12-26)

## 9884. RONDO multi-tenant robot-serving measurement on 8 Ascend 910C NPUs with up to 48 concurrent robots: executing complete denoising trajectories as indivisible units restricts batching across differing step counts, while per-step continuous batching incurs prohibitive kernel-launch and scheduling overheads — both naive granularities fail — and segmented execution with accelerator-resident zero-copy state reduces latency up to 73.5%, achieving up to 9.4x higher task completion over round-based baselines and over 15x over monolithic backends, which suffer catastrophic buffer starvation at scale. Execution granularity is a first-order serving decision invisible in single-request evaluation: the unit of work that seems natural (the whole trajectory) collapses under multi-tenant concurrency, and the unit that maximizes batching (the step) pays prohibitive per-invocation overhead. The correct granularity is intermediate and must be discovered by measurement — serving-system design cannot be read off the algorithm structure. https://arxiv.org/abs/2612.00673

- Grade: A-
- Bucket: measurement-validity
