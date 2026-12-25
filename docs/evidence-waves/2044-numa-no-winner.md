# Wave: entry 2044 (2026-12-25)

## 2044. no numa process-level policy dominates: interleave geomean 1.08x but worse than default in 44 of 144 cases — localalloc 1.12x, worse in 19 — controlled sweep — https://arxiv.org/abs/2611.07105
- Grade: A- (controlled policy sweep, statistical honesty)
- Bucket: numa. The numa-policy ambiguity quantified: every static policy loses in a substantial fraction of cases — interleave nearly a third of the time, localalloc an eighth — while winning on average. The geomean hides the distribution. This is exactly the hardware-workload-dependent shape that justifies read-only advisory: there is no correct static answer to automate, only measurement-guided choice.
