# Wave: entry 1768 (2026-12-25)

## 1768. pcie contributes 77-90 percent of end-host network latency: 900ns of a 1000ns round trip for small packets — understanding pcie measurement — https://doi.org/10.1145/3230543.3230560
- Grade: A- (peer-reviewed measurement)
- Bucket: hardware-limits. The interconnect dominates network latency physics: small-packet round trips are almost entirely PCIe traversal, not wire or software. Small-message clustering (inference RPC, thunderbolt fabrics) is fighting hardware physics, not tunable overhead — corroborates the usb4-latency-bound finding at the hardware level.
