# Wave: entry 1719 (2026-12-24)

## 1719. gb10 c2c link has headroom, dram is the ceiling: nvidia-smi c2c reports 8 links at 43.125 gb/s each (345 gb/s per direction) against 273 gb/s lpddr5x — cpu and gpu share the same memory ceiling — dgx spark field manual — https://www.aienos.com/spark/
- Grade: B+ (direct driver-report arithmetic on target hardware)
- Bucket: gb10-architecture. Interconnect is not the bottleneck on GB10: the C2C link outruns the DRAM behind it by 26%. Every GPU read comes from the same LPDDR5X the CPU uses — bandwidth planning must treat 273 GB/s as the shared system ceiling, which means CPU-side activity during decode directly steals GPU token throughput. Also: NVIDIA's own documents disagree on the coherency protocol (CHI-G vs CHI-E), so vendor documentation is not even internally consistent here.
