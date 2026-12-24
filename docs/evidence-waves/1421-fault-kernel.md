# Wave: entry 1421 (2026-12-24)

## 1421. page-fault cost on nvme is kernel overhead not disk io: page-table walks swap-cache lookups and bookkeeping dominate — ispass measurement — https://doi.org/10.1109/ispass69572.2026.00022
- Grade: A (peer-reviewed measurement methodology)
- Bucket: page-faults. The swap-latency culprit unmasked: on modern NVMe the kernel's own overhead — page-table walks, swap-cache lookups, block-layer bookkeeping, interrupt handling — exceeds the actual disk I/O time. Fast storage doesn't fix swap latency because storage was never the bottleneck: corroborates and deepens the kernel-path finding with attribution detail.
