# Wave: entry 4710 (2026-12-26)

## 4710. cgroup memory accounting charges shared pages on first touch so restarted containers do not account pages already in memory making cgroup-reported usage wrong and oom selection target the wrong victim — production incident — https://nllqi2fkfy-prod.usenix.org/system/files/srecon21_slides_ahammed.pdf

- Grade: A- (production incident analysis, USENIX SREcon)
- Bucket: linux-memory. The cgroup accounting structural flaw: first-touch charging makes container memory visibility wrong exactly when ownership changes making limit enforcement misguided — accounting wrong. victim misselected. structural.
