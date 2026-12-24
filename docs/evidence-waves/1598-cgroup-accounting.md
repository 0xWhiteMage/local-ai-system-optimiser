# Wave: entry 1598 (2026-12-24)

## 1598. cgroup memory accounting silently diverges from reality: page cache reported per-cgroup undercounts what the hierarchy sees, misleading operators about actual application footprint — production postmortem — https://nllqi2fkfy-prod.usenix.org/system/files/srecon21_slides_ahammed.pdf
- Grade: B+ (production incident analysis)
- Bucket: cgroups. A production search fleet's memory crisis traced to accounting divergence: application cgroup showed 31GB cache while the real usage was 44GB — the hierarchy-level accounting hole made operators misdiagnose capacity for months. Container memory metrics require hierarchy-aware reading: per-cgroup numbers are not additive truth. Capacity planning from cgroup-reported cache is systematically wrong.
