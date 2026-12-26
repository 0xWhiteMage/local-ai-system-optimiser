# Wave: entry 3029 (2026-12-26)

## 3029. retbleed ibpb mitigation costs 1147 percent runtime overhead on io-heavy workloads: security mitigation costs are workload-shape-dependent by orders of magnitude — systematic measurement — https://dl.acm.org/doi/10.1145/3708821.3736197

- Grade: A (peer-reviewed systematic measurement)
- Bucket: kernel. The mitigation-cost variance quantified: security boundaries cost nothing for compute-bound work and over 10x for boundary-crossing io work — the same kernel configuration is free or catastrophic depending on workload. Validates why os-level performance comparisons must control kernel versions and mitigation states: security posture is an unmeasured performance variable.
