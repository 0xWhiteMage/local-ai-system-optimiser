# Wave: entry 3491 (2026-12-26)

## 3491. no single static division of swapping between in-memory compression and nvme ssd consistently provides good performance: modern nvme has closed the gap enough that the hierarchical default no longer holds — measurement — https://2025.eurosys.org/posters/final/eurosys25posters-final108.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The swap-backend no-universal-answer replicated at mechanism level: compression-first hierarchy was calibrated on slow disks and fast nvme invalidates the ordering — the right split is load-and-device-dependent. Another fixed default invalidated by hardware evolution. Adaptive splitting required because the optimum moves.
