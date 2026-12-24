# Wave: entry 1636 (2026-12-24)

## 1636. wan-scale tcp buffer sizing is real arithmetic: throughput capped at buffer/rtt, and long-haul links need bdp-sized buffers — but autotuning handles it since kernel 2.6 — ethz analysis — https://doi.org/10.3929/ethz-b-000177855
- Grade: B+ (systematic analysis)
- Bucket: networking. The physics is real but the action is automated: maximum sending rate = buffer size / RTT, so single-stream throughput is buffer-capped — yet Linux autotuning has sized buffers adaptively for two decades. Manual tuning guides target a problem the kernel already solves; the residual cases are exotic (huge BDP WAN, memory-constrained embedded). Confirms networking sysctls belong in read-only advisory territory.
