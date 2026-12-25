# Wave: entry 1809 (2026-12-25)

## 1809. execution-idle measured across 756 production gpus for 31 days: intervals where the gpu is allocated but all activity below 5 percent are common under default vendor dvfs — cluster telemetry — https://ar5iv.labs.arxiv.org/html/2604.04745
- Grade: A (large-scale production telemetry)
- Bucket: gpu-power. The idle-power waste is not a homelab artifact: production clusters with exclusive whole-gpu allocations carry execution-idle intervals at scale — allocated, resident, doing nothing. Default vendor dvfs does not capture this energy because the mechanisms are coarse-grained. Underutilization is a fleet-level energy cost measured in production, strengthening the case that idle configuration is a first-order variable everywhere.
