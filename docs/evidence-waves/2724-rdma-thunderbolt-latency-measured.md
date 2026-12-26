# Wave: entry 2724 (2026-12-26)

## 2724. rdma over thunderbolt 5 on mac studio drops memory access latency 300us to under 50us: clustering now adds performance for huge models — but tcp over thunderbolt crashed and rebooted both macs — operator measurement — https://www.jeffgeerling.com/blog/2025/15-tb-vram-on-mac-studio-rdma-over-thunderbolt-5/

- Grade: B (controlled operator measurement)
- Bucket: apple-memory. The Apple cluster interconnect quantified: rdma cuts memory access latency 6x and clustering becomes net-positive for large models. Warning embedded: plain tcp over thunderbolt hard-crashed both machines — the apple networking stack outside the rdma path is not load-safe, another apple platform stability caveat for clustered serving.
