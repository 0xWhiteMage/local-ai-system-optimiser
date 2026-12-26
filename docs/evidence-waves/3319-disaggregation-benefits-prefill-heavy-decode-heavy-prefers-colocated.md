# Wave: entry 3319 (2026-12-26)

## 3319. systematic large-scale study finds prefill-decode disaggregation most effective for prefill-heavy traffic and larger models while decode-heavy traffic prefers colocated designs — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/d49cee5f3a79d97d719df255689d83d7-Paper-Conference.pdf

- Grade: A (peer-reviewed systematic study)
- Bucket: serving. The disaggregation verdict shape across hundreds of thousands of design points: the architecture decision is workload-mix-determined with no universal winner. Personal single-user inference is decode-heavy — exactly the regime where colocation wins. Confirms the earlier equal-resource replication: disaggregation is a datacenter technique for datacenter traffic patterns.
