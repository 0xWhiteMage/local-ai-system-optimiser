# Wave: entry 9578 (2026-12-26)

## 9578. Physical-cluster measurement: servers beneath serverless platforms draw most of their power while idle, so energy does not scale to zero with workload — extending scale-to-zero from function instances to physical nodes cuts mean power draw by 39.6% on a bursty trace-based workload and 46.7% on a sparse one with no detectable change in median latency, but the cost lands in the tail where invocations arriving while all workers are off wait about a minute for boot. Idle-power elimination is achievable and quantified, but the latency cost is a tail phenomenon invisible to median-based evaluation. https://arxiv.org/abs/2611.14026

- Grade: A
- Bucket: power-governance
