# Wave: entry 1733 (2026-12-24)

## 1733. decode clusters near 4 flop/byte arithmetic intensity across jetson thor a100 and h200 — cross-platform measurement — https://sc26.supercomputing.org/proceedings/posters/poster_files/rpost249s2-file3.pdf
- Grade: B+ (cross-platform measurement)
- Bucket: hardware-limits. Decode's memory-boundness is hardware-invariant: arithmetic intensity ~4 FLOP/byte on embedded, datacenter-A, and datacenter-H parts alike. The energy per token differs 2.4x across platforms for identical work (0.29 vs 0.69 J/token) — hardware selection dominates tuning for energy, corroborating the Watt Counts finding independently.
