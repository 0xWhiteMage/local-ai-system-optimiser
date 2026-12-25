# Wave: entry 1985 (2026-12-25)

## 1985. production gpu utilization is 26 percent at fleet scale: sharing raises it to 76 — but naive mps sharing systematically degrades memory-bound co-runners — 20000-gpu production deployment — https://arxiv.org/abs/2303.13803
- Grade: A (production deployment at scale)
- Bucket: gpu-sharing. The utilization waste quantified at the largest scale: three quarters of gpu capacity idle in production clusters because dedication wastes more than sharing costs. But the protective machinery matters: mps alone cannot guarantee latency-critical performance — memory contention systematically degrades both applications. Replicates the workstation-scale evidence: gpu sharing is a managed-isolation problem, not a free win. Relevant to multi-tenant inference hosts: co-location without sm/memory partitioning is the misconfiguration, not sharing itself.
