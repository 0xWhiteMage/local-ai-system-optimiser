# Wave: entry 1209 (2026-12-24)

## 1209. decode compute saturates near 16 tpcs while prefill is compute-bound — colocation characterization — https://doi.org/10.1109/icaicta72237.2026.11811767
- Grade: A (peer-reviewed, TPC-granularity spatial partitioning experiments)
- Bucket: compute-partitioning. Colocated inference characterization: decode saturates near 16 texture processing clusters — beyond which more compute adds nothing — while prefill scales with compute. Static spatial partitioning wins tight-SLO regimes but collapses when burst direction reverses (21% attainment); dynamic arbitration degrades more gracefully (51%). Partitioning strategy is workload-stability dependent.
