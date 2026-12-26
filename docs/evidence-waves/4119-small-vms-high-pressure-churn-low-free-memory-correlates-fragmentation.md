# Wave: entry 4119 (2026-12-26)

## 4119. small vms with minimal idle memory experience high memory pressure and churn correlating with fragmentation: memory overcommitment is the fragmentation driver — measurement — https://arxiv.org/html/2401.03523

- Grade: A (production measurement study)
- Bucket: linux-memory. The overcommit fragmentation link documented across 248 machines: machines sized with minimal free memory show highest fragmentation because constant reclaim churn scatters allocations — memory efficiency causes memory fragmentation. Tight memory fragments. Headroom is contiguity insurance.
