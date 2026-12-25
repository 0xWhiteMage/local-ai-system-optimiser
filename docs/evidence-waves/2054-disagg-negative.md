# Wave: entry 2054 (2026-12-25)

## 2054. prefill-decode disaggregation loses to colocated baseline on ttft when gpus are equivalent: interference cost smaller than halved-batch benefit — systematic re-evaluation — https://arxiv.org/html/2601.08833
- Grade: A- (controlled re-evaluation)
- Bucket: serving-config. Important negative replication: the celebrated disaggregation result does not survive equal-resource comparison — splitting batch across two colocated gpus beat disaggregated ttft at every batch size. Disaggregation wins specifically for prefill-heavy traffic and large models per the large-scale study. Another inversion of an accepted serving truth when measured properly — the pattern of the ledger.
