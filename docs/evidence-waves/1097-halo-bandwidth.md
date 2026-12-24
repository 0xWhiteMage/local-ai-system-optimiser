# Wave: entry 1097 (2026-12-24)

## 1097. strix halo measured bandwidth: gpu copy 82 percent of spec, cpu stream only 39.6 percent — pondhouse-data tuning study — https://www.pondhouse-data.com/blog/strix-halo-llama-cpp-local-ai-tuning
- Grade: B+ (controlled single-system measurements, power telemetry, methodology documented)
- Bucket: bandwidth-reality. Ryzen AI Max+ 395 measured: GPU device-copy bandwidth 204-211 GB/s of the 256 GB/s spec (82%), dropping at 1 GiB copies; CPU STREAM copy only 101.5 GB/s (39.6%) — the GPU's share of unified bandwidth far exceeds what CPU threads can pull, so CPU-offload paths are doubly disadvantaged beyond raw capacity.
