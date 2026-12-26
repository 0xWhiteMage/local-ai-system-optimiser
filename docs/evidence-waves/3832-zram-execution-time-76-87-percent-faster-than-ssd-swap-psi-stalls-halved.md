# Wave: entry 3832 (2026-12-26)

## 3832. zram reduces execution time 76-87 percent and psi full stall time 54-82 percent versus ssd swap under memory constraint while no-swap oom-kills every run — measurement — https://doi.org/10.60032/jiit.2026.4.3.87

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The zram-versus-ssd-swap quantification: compressed memory swap is dramatically better than disk swap under identical workloads — swap medium matters more than swap policy. But the compression tax lands on cpu neighbors per entry 3303. Zram is validated as the least-bad overflow option, still read-only advisory in the project.
