# Wave: entry 4854 (2026-12-26)

## 4854. linux memory management performs lru aging work even during urgent memory acquisition and holds lru locks unnecessarily making reclaim slower exactly when speed matters — measurement — https://doi.org/10.1109/iccd58817.2023.00078

- Grade: B+ (controlled measurement, kernel implementation)
- Bucket: linux-memory. The reclaim priority inversion: housekeeping continues during memory emergencies making urgent reclaim pay non-urgent costs — inverted priorities. implementation artifact. kernel-fixable.
