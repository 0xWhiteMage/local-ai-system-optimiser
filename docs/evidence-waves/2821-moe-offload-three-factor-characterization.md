# Wave: entry 2821 (2026-12-26)

## 2821. moe offload on 24gb gpu characterized: expert placement trades throughput for vram near-linearly 153 to 52 tok/s, decode saturates at 8 threads and adding cores lowers throughput, quantizations collapse into narrow band because bandwidth governs — 80-configuration measurement — https://doi.org/10.1109/icitce70363.2026.11741414

- Grade: A- (peer-reviewed controlled measurement)
- Bucket: serving-moe. The moe-offload physics isolated one factor at a time: once experts live in system ram, decode is dram-bandwidth-bound — more cpu threads make it worse, quantization width stops mattering, and placement becomes a linear speed-for-capacity dial. The transferable result is mechanistic: commodity hardware moe serving is governed by memory bandwidth, not core count or arithmetic width.
