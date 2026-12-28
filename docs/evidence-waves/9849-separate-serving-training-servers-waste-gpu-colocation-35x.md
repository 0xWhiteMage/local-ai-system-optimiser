# Wave: entry 9849 (2026-12-26)

## 9849. LeMix empirical analysis of co-located LLM serving and continuous retraining: common practice separates these workloads onto distinct servers in isolated phases, causing substantial GPU idleness and delayed adaptation — the inefficiencies stem from dynamic request arrivals during serving and workload heterogeneity in pipeline-parallel training — while interference-aware co-location improves throughput by up to 3.53x and delivers up to 2.12x higher response-time SLO attainment without compromising serving responsiveness. Workload isolation is the expensive default, not the safe one: the interference cost of co-execution is measurable and schedulable, while the idleness cost of separation is structural and continuous. Utilization assumptions embedded in capacity planning reflect isolated-workload folklore that no longer matches how these systems are actually provisioned. Co-execution interference is a quantifiable scheduling input, not a reason to waste hardware. https://arxiv.org/abs/2507.21276

- Grade: A-
- Bucket: measurement-validity
