# Wave: entry 1213 (2026-12-24)

## 1213. gh200 concurrent host-memory and hbm access: c2c 419 gb/s versus cpu memory 476 gb/s versus hbm 3.63 tb/s — BOOST — https://arxiv.org/abs/2609.13592
- Grade: A- (controlled peak-bandwidth measurements per path)
- Bucket: memory-topology. GH200 path bandwidths quantified: HBM 3.63 TiB/s, CPU memory 476 GiB/s, NVLink-C2C 419 GiB/s — the C2C interconnect nearly matches the CPU memory bandwidth itself, so GPU access to host memory is almost as fast as the CPU's own access. Concurrent use of both tiers effectively extends bandwidth for weight streaming — the tiering opportunity quantified.
