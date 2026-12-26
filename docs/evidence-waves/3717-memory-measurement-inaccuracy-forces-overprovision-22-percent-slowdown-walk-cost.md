# Wave: entry 3717 (2026-12-26)

## 3717. current os memory measurement is inaccurate enough to force over-provisioning or risk termination: precise measurement itself costs 22 percent slowdown from page-walk overhead creating a cost-accuracy trade-off — measurement — https://par.nsf.gov/servlets/purl/10358304

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The measurement cost-accuracy dilemma documented: accurate memory accounting requires walking page lists frequently enough to matter but that walking itself degrades the workload being measured — oses reduce frequency sacrificing accuracy. Memory observability is not free. Capacity planning errors are measurement-system failures.
