# Wave: entry 3846 (2026-12-26)

## 3846. default oom handling exhibits imperfect victim locality with collateral kills of processes outside the offending container measured across 50 trials: the kernel operates at process level without container semantics — measurement — https://doi.org/10.1109/tsc.2026.3698682

- Grade: B+ (controlled measurement)
- Bucket: oom. The oom blast-radius quantified: critical sidecars die alongside offenders because selection is process-granular not container-aware — inference processes are structurally victimized because they are large by design. The kill mechanism cannot express operational intent. oom remains correctly experimental: the default machinery is semantically wrong for containerized deployment.
