# Wave: entry 2021 (2026-12-25)

## 2021. low-latency kernel configurations approach real-time performance at a fraction of the cpu overhead: full rt kernels consume measurably more cpu reducing user throughput — telco measurement — https://people.computing.clemson.edu/~jmarty/projects/lowLatencyNetworking/papers/TGIF-middleware/Low-Latency_WP_Canonical_01.10.18.pdf
- Grade: B+ (industry measurement)
- Bucket: kernel-config. The kernel preemption tradeoff quantified: rt kernels buy latency with user-visible throughput cost, low-latency configurations capture most of the latency benefit at small cost. For inference hosts the kernel config question is distro-settled in practice — but the measurement confirms throughput and latency are traded, not both improvable. Matches the no-free-lunch pattern across the ledger.
