# Wave: entry 1180 (2026-12-24)

## 1180. prefill-decode disaggregation systematic study: most effective for prefill-heavy traffic and large models; generation-heavy favors colocation — MLSys — https://proceedings.mlsys.org/paper_files/paper/2026/file/d49cee5f3a79d97d719df255689d83d7-Paper-Conference.pdf
- Grade: A (peer-reviewed, hundreds of thousands of design points, production-scale)
- Bucket: disaggregation. The first systematic disaggregation study: benefits invert by traffic pattern — prefill-heavy workloads gain substantially at moderate-high interactivity while generation-heavy workloads favor piggybacked colocation at low-moderate interactivity. Disaggregation is not a universal win; dynamic rate matching and elastic scaling determine whether it pays at all.
