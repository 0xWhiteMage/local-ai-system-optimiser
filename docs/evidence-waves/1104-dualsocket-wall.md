# Wave: entry 1104 (2026-12-24)

## 1104. dual-xeon 16-channel only 15 percent faster than single 8-channel: bandwidth efficiency collapses 64 to 35 percent at scale — llama.cpp discussion 19037 — https://github.com/ggml-org/llama.cpp/discussions/19037
- Grade: B+ (detailed controlled comparison with measured MLC bandwidth, numactl variations)
- Bucket: numa-scaling. DeepSeek-V3 CPU decode: doubling sockets/channels (280 to 560 GB/s theoretical) gained only 15% (6.33 to 7.32 tok/s even with numactl) — bandwidth efficiency fell from 64% to 35% of peak. Cross-socket synchronization, not bandwidth, binds at dual-socket scale; independent corroboration of the NUMA scaling wall.
