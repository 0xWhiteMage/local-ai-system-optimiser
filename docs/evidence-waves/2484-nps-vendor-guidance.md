# Wave: entry 2484 (2026-12-25)

## 2484. amd vendor documents nps selection by workload instance count: nps4 for four plus pinned instances, nps1 for one — performance impact 1-9 percent only with careful numa binding — vendor documentation — https://docs.amd.com/api/khub/documents/k8tanL56tO_1UTjGPZv~sQ/content
- Grade: A+ (vendor documentation)
- Bucket: numa. The numa-partitioning decision vendor-documented as workload-count-dependent: the firmware setting's optimum is how many pinned instances you run. Even the vendor says there is no universal nps answer — it's a topology-match decision requiring application awareness. Replication at vendor grade of the numa-configuration-is-workload-shaped evidence: validates read-only posture since correct tuning needs per-deployment decisions.
