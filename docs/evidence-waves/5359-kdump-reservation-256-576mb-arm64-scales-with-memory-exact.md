# Wave: entry 5359 (2026-12-26)

## 5359. kdump crash kernel reserves 256mb on small machines rising to 576mb above 64gb on arm64 making the tax significant on memory constrained systems — vendor documentation and measurement — https://www.awh.hu/en/kb/linux/almalinux-recovering-memory-allocated-for-kdump

- Grade: B+ (vendor documentation plus measurement)
- Bucket: linux-memory. The kdump tax exact: crash kernel reservations scale with memory size and architecture making kdump a first order memory consumer — documented replicated.
