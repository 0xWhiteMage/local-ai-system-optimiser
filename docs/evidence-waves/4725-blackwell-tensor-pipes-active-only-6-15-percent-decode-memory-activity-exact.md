# Wave: entry 4725 (2026-12-26)

## 4725. llama 70b fp8 decode on rtx pro 6000 blackwell keeps tensor pipes active only 6-15 percent and memory activity 24-56 percent delivering only 4-6 percent of dense fp8 compute peak confirming memory-bound dispatch-limited decode — measurement — https://doi.org/10.5281/zenodo.23521976

- Grade: B+ (controlled measurement, 150-point sweep)
- Bucket: gpu. The blackwell decode utilization profile: compute utilization is single-digit while memory stays below half making decode simultaneously memory-bound and bandwidth-unsaturated — 4-6% of peak compute. launch-limited. cross-generation replication.
