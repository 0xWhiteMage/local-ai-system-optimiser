# Wave: entry 3982 (2026-12-26)

## 3982. prefill-decode disaggregation is most effective for prefill-heavy traffic and larger models with benefits not guaranteed generally: large-scale pragmatic deployment evidence — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/d49cee5f3a79d97d719df255689d83d7-Paper-Conference.pdf

- Grade: A (mlsys production measurement)
- Bucket: serving. The disaggregation applicability boundary validated at scale: benefits concentrate in prefill-heavy large-model regimes while decode-heavy small-model deployments may not pay the coordination cost — architecture choice is workload-shaped even in production. Disaggregation is conditional not universal. Serving architecture needs workload analysis first.
