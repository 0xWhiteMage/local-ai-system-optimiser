# Wave: entry 2080 (2026-12-25)

## 2080. production llm arrivals are bursty beyond any single stochastic model: cv above 1, best-fit distribution varies per workload — no universal arrival model — production trace characterization — https://nllqi2fkfy-prod.usenix.org/system/files/nsdi26-xiang-servegen.pdf
- Grade: A (production traces, peer-reviewed)
- Bucket: serving-reliability. The capacity-planning uncertainty quantified: real arrivals fit no single distribution — gamma for one workload, weibull for another, exponential for a third — and burstiness shifts over time. Static provisioning for the peak costs 5.5-7.6x more than dynamic. Every serving benchmark using poisson arrivals measures a fantasy workload. For personal inference hosts: bursty interactive use is the normal case, meaning capacity sized to average load fails exactly when needed.
