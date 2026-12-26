# Wave: entry 4759 (2026-12-26)

## 4759. numa balancing scans at most 2.5 gib per second taking 10-60 seconds for one pass over a 26 gib process making scan-based placement structurally too slow for large-memory workloads — measurement — https://arxiv.org/abs/2612.28865

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The scan rate ceiling: autonuma needs up to a minute per address-space pass making it permanently stale for inference-scale memory footprints — 60s lag. structurally slow. read-only validated again.
