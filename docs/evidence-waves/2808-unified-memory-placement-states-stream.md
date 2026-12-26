# Wave: entry 2808 (2026-12-26)

## 2808. cuda unified memory stream study on gh200 and gb10: one streaming kernel exposes large differences among resident migrated prefetched reused and oversubscribed states — placement state determines bandwidth — measurement — https://ieeexplore.ieee.org/document/11728324/

- Grade: B+ (peer-reviewed measurement)
- Bucket: gpu-memory. The unified-memory performance spectrum replicated with minimal methodology: a single stream kernel measures radically different bandwidth depending on placement state — the interface hides which state you are in. Validates the 300x-range finding with simpler means: software cannot predict performance without knowing placement, and placement is a runtime accident unless deliberately controlled.
