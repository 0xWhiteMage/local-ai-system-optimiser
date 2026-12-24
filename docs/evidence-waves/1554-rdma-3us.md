# Wave: entry 1554 (2026-12-24)

## 1554. rdma hardware offload achieves 3 microsecond 64kb transfer latency versus 48 for standard tcp: kernel network stack cost is 16x — transport measurement — https://doi.org/10.5281/zenodo.24692471
- Grade: B+ (controlled latency analysis)
- Bucket: clustering. The kernel-network-stack tax at transfer scale: standard TCP/IP costs 48us for a 64KB transfer where hardware-offloaded RDMA costs 3us — 16x — with kernel context switching, buffer copies, and TCP state machine as the itemized causes. Corroborates the USB4 stream-transport finding independently: the kernel path is the overhead, hardware transports bypass it.
