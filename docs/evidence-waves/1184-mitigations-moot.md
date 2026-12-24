# Wave: entry 1184 (2026-12-24)

## 1184. transient-execution mitigation costs declined 10x to 3 percent on modern cpus; compute-intensive workloads unaffected — ACM performance evolution — https://doi.org/10.1145/3492321.3519559
- Grade: A (peer-reviewed, multiple processor generations, per-mitigation attribution)
- Bucket: mitigations. Measured across generations: OS-intensive workloads dropped from heavy overhead to ~3% on modern CPUs because hardware mitigations replaced software ones, while VMs and compute-intensive single-process workloads never showed significant slowdowns on any processor. Memory-bandwidth-bound LLM inference is exactly the compute-intensive class — mitigations=off would gain nothing measurable while costing security; the disable advice is measured as pointless for this workload.
